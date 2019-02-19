In this tutorial we will created a simple TODO app using Plumier, SQL and ReactJS. There will be 3 main part on this tutorial:

1. Create core project that will contains shareable domain that can be used by UI and Server
2. Create simple restful service using Plumier for TODO app. Uses [knex](https://knexjs.org/) for data access that can target many databases. Use schema migration to proper version control the database schema. Add validation to the domain to prevent user input bad data to the server.
3. Create simple UI for TODO app which calls the restful service provided by Plumier. For simplicity and future support we use the new react hook feature.

# Project Description
TODO App has one textbox input to submit the todo. Submitting todo done by pressing enter. Todo text should not longer than 64 characters.

Todo can be mark as completed by clicking checkbox at the left. Completed todo will be stroked through.

Todo can be deleted using delete hyperlink on the right (only visible when hover the todo item). Deleted todo will not visible on the list.

The UI will be like below:

![todo app](images/01-todo-app.png)

You can download the complete source code of the project [here](https://github.com/ktutnik/plumier-sql-react-starter/archive/tutorial-01-simple-todo.zip)

# Prerequisite
To be able to successfully create the app you need to install software below:
* [NodeJS](https://nodejs.org/en/download/) version 10+ (required)
* [Yarn](https://yarnpkg.com/lang/en/docs/install) (required)
* [VSCode](https://code.visualstudio.com/download) (recommended)
* [httpie](https://httpie.org/#installation) (recommended)
* [Debugger For Chrome](https://marketplace.visualstudio.com/items?itemName=msjsdiag.debugger-for-chrome) VSCode extension

# Project Setup
We will use [Plumier SQL React Basic Starter](https://github.com/ktutnik/plumier-sql-react-starter) for easier setup the project. It already setups:

* Monorepo using yarn workspace
* Project setup for Core, Server and UI
* Predefined npm script to start and build project.
* Predefined VSCode launch script to debug server or UI.

Refer to the [project readme file](https://github.com/ktutnik/plumier-sql-react-starter/blob/master/README.md) for more information

### File Structure
Start by [download the project starter](https://codeload.github.com/ktutnik/plumier-sql-react-starter/zip/master), extract to directory you like and open with VSCode.

Project starter is a [monorepo project](https://yarnpkg.com/blog/2017/08/02/introducing-workspaces/) contains 3 projects: Core, Server and UI like picture below:

![File Structure](images/01-file-structure.png)

Each projects is a regular JavaScript project with their own `package.json`

* Core project, is a project contains shareable code that can be used in Server or UI. This project should dependent to a pure JavaScript package (should not contains NodeJS related packages or React related packages). 
* Server project is a Plumier project that will be serve the JSON API. By default it hosted in its own web server `http://localhost:8000`.
* UI Project is a React app created using `create-react-app`. By default starter project comes with TypeScript version of React app, you can delete and generate your own version using `create-react-app` if you like.

Benefit of using monorepo setup is you can use single tools (editor, testing tools, debugger, git repository) for UI and Server.

### Setup
Open VSCode integrated terminal and install dependencies by enter command below:

```
$ yarn install
```

Start the project using predefined npm script

```
$ yarn start
```

Basic react app will be launch in the browser with url `http://localhost:3000`. Server side also running in different port `http://localhost:8000` which will provided restful service, that we will program later. 

# Add Domain Object
Domain object is representation of business entity in our code base. You can think the Domain is a set of data that will be saved to database to represent the Todo object.

In Plumier app, Domain is a data contract that will be shared by the UI and the Server which provide type safety to prevent mistype of domain member (property).

From the Project Description section, TODO App only has one domain which like below:

```javascript
Todo {
    title: string,
    completed: boolean
}
```

We can add more general domain members (properties) that is database related such as id, timestamp, delete flag etc. All those members already provided by the project starter in the `DomainBase` class inside `packages/core/src/domain.ts` directory. So we only need to extends that domain in our new Todo domain. 


Open the `packages/core/src/domain.ts` file and put code below at the bottom of the file

```typescript
@domain()
export class Todo extends DomainBase {
    constructor(
        public title: string, 
        @val.optional() 
        public completed?: boolean
    ) { super() }
}
```

Above is our Todo domain, its contains 2 parameter properties and extends `DomainBase` to get other properties such as id, timestamp and deleted flag.

`@domain()` decorator on our domain class is required when using parameter properties. Its inform Plumier to treat all domain parameter as properties after transpile.

> If you come from Java or .Net world, you might wonder why would use Class for a data contract instead of interface.
> 
> The fact is in TypeScript interface will be erased after transpile, its impossible for Plumier to get metadata information such as domain name, property name, property data type etc, which will be used for further process such as validation, type conversion, parameter binding etc.

On above todo domain, we used parameter properties. Parameter properties is a constructor parameter that has public modifier which automatically treated as property. 

Using parameter properties is best practice when `strict:true` enabled in the `tsconfig.file`. Because non optional property can't be set null.

The `completed` property will get its own default value on the SQL table that we will define later on the schema migration. So we skip checking validation by adding `@val.optional()` decorator (by default all properties is required).



# Schema Migration
Schema migration is good solution to version control our database schema, it is part of continuous delivery which provide automatic schema modification (and rollback) during deployment.

Just keep going for now, we will discuss about the benefit of schema migration on the next tutorial after we added more requirement to our TODO App.

### Migration File
[knex](https://knexjs.org/) provided schema migration to version control our database schema. The project starter already provide setup for knex schema migration for convenient.

Go to `packages/server/migrations/v1.0.0_initial.ts`. This is our initial database schema for version 1.0.0. Add the following code for `up` and `down` function.

```typescript
export async function up(knex: Knex): Promise<any> {
    return knex.transaction(trx => {
        return trx.schema
            .createTable("Todo", t => {
                baseTable(t, trx)
                t.string("title", 64)
                t.boolean("completed").defaultTo(false)
            })
    })
};

export async function down(knex: Knex): Promise<any> {
    return knex.transaction(trx => {
        return trx.schema
            .dropTable("Todo")
    })
};
```

Code above showing that we setup code to add new table on `up` function. And we remove the table on `down` function. `up` function will be called when we migrate the schema, `down` function will be called when we rollback the migration.

We call `baseTable()` function which is provided by the project starter to setup columns of the `DomainBase` class.

`title` column is of type string (varchar) with data length 64 bytes. `completed` is type of boolean (bit) is an optional column which by default will have `false` value. 

### Setup MySQL
knex can target many database, they are: Postgres, MSSQL, MySQL, MariaDB, SQLite3, Oracle, and Amazon Redshift. But on this example we will use MySQL.

Project starter doesn't come with default database driver, we need to install driver manually. 

Go to VSCode integrated terminal and enter command below

```bash
$ yarn workspace server add mysql2
```

Above code will install `mysql2` package only for `server` project and update the `packages/server/package.json` properly.

Navigate to file `packages/server/knexfile.ts` and uncomment the `client` configuration into `mysql2`. 

Create an empty MySQL database named `Todo` using PHP My Admin or other MySQL client.

Create new file `packages/server/config.yaml` to save server configuration. You can use other configuration like `dotenv` but yaml provided more advanced configuration.

Add database uri in server config file in `packages/server/config.yaml` like below:

```yaml
dbUri: "mysql://<user>:<password>@<server>/todo"
```

Change appropriately on the `<user>` `<password>` and `<server>` example:

```yaml
dbUri: "mysql://root:123456@localhost/todo"
```

### Execute Migration
Starter project provided npm script to execute the migration, defined in `packages/server/package.json`

Enter below command on the VSCode integrated terminal to execute the migration:

```
$ yarn workspace server migrate:latest
```

Check using MySQL client app (PHP My Admin or other) if our `Todo` table created properly with some columns. If you using terminal client the table schema will be like below:

![schema](images/01-table-schema.png)

# Plumier Route Generation System
To serve a restful service we need to create controller to handle requested resources. Plumier by default will look into `controller` folder and generate resource route based on pattern below:

```
/<directories>/<controller name>/action/<parameters>
```

First Plumier will look into directories as the root route. Next it will traverse through all `.ts` or `.js` files and look for classes which named end with `Controller` (case insensitive), other class that hasn't end with `Controller` will be skipped from route generation. Next it will traverse through all method contained by controller and generate routes. 

Plumier has `@route` decorator to override the route http method (GET, POST, PUT, DELETE). 

Complex route can be generated using above logic, refer to [route generation cheat sheet](route-generation-cheat-sheet) for more information.

# Routes
Now we ready to program the restful service. To follow restful best practice we will created several routes to serve the resource request.

| Route         | Http Method | Description       |
| ------------- | ----------- | ----------------- |
| /api/todo     | GET         | Get all todo      |
| /api/todo/:id | GET         | Get todo by id    |
| /api/todo     | POST        | Add todo          |
| /api/todo/:id | PUT         | Modify todo by id |
| /api/todo/:id | DELETE      | Delete todo by id |

All above routes will be handled by one controller named `TodoController`. Notice the name end by `Controller`. We will put this controller inside `api` directory so Plumier will generate `/api/todo` route automatically for us.

Navigate to `packages/server/src/controller` add `api` directory. Add `todo-controller.ts` file inside `api` directory and type code below:

```typescript
import { route } from "@plumier/core"
import { Todo } from "core"

import { Repository } from "../../repository/generic-repository"
import { val } from "plumier";

export class TodoController {
    private readonly repo = new Repository<Todo>("Todo")

    @route.get("")
    all(@val.optional() offset:number = 0, @val.optional() limit:number = 50) {
        return this.repo.find({ deleted: false }, offset, limit)
    }

    @route.get(":id")
    get(id: number) {
        return this.repo.findById(id)
    }

    @route.post("")
    save(data: Todo) {
        return this.repo.add(data)
    }

    @route.put(":id")
    update(id: number, @val.partial(Todo) data: Partial<Todo>) {
        return this.repo.update(id, data)
    }

    @route.delete(":id")
    delete(id: number) {
        return this.repo.delete(id)
    }
}
```

Above controller implementation look so naive, look like we trust all user input and directly save it to database without further processing. 

Actually that is one of Plumier feature. Plumier done some default data sanitation before pass the user data input into controller parameter. By default it will done type conversion, validation and remove unwanted field, that defined on the domain. We will discuss about advance security feature on the next tutorial.

Save the file, if you already started the project you will see VSCode integrated terminal will print messages showing some routes generated like below

```
Route Analysis Report
[1] 1. TodoController.all(offset, limit) -> GET    /api/todo
[1] 2. TodoController.get(id)            -> GET    /api/todo/:id
[1] 3. TodoController.save(data)         -> POST   /api/todo
[1] 4. TodoController.update(id, data)   -> PUT    /api/todo/:id
[1] 5. TodoController.delete(id)         -> DELETE /api/todo/:id
[1] 6. HomeController.index()            -> GET    /
```

# Code Explanation
`TodoController` above enough to serve all required routes. Let take a closer look at the code, we will examine the code part by part.

### Import Domain from Core
The most important part on above code is we import our domain from the `core` project.

```typescript
import { Todo } from "core"
```

`Todo` domain decorated with some decorators. We use it in the `save` and `modify` method. Internally it will provided metadata information for [validation](validation), data [type conversion](converters) and [parameter binding](parameter-binding). So we don't need extra programming to do that.

It provided data contract so VSCode can provided proper autocomplete and add type safety to prevent mistype of Todo property. We don't see these benefit in server side yet, We will se more on the UI side.

Yarn will add symlink of our Core project to the root `node_modules` so we use package import `"core"` instead of using relative import `"../../../core/src"`. But keep in mind using Yarn workspace is not for import shortener. But separate and isolate code into some packages. 

### Use Generic Repository

```typescript 
private readonly repo = new Repository<Todo>("Todo")
```

Above code create a readonly property with instance of generic repository with some common CRUD functionalities which will interact with the database. `Todo` string passed in the constructor is the name of the table.

If you curious about the implementation of the generic repository you can check into the `packages/server/src/repostiory/generic-repository.ts` file. The code is quite straight forward and easy to understand. It uses knex query builder to do CRUD.

### Get All Todos

```typescript
@route.get("")
all(@val.optional() offset = 0, @val.optional() limit = 50) {
    return this.repo.find({ deleted: false }, offset, limit)
}
```

Above code will generate route `GET /api/todo?ofset=<number>&limit=<number>` offset and limit is optional.

`@route.get("")` means that `all` method should generated into `GET` route but method name should be skipped, thus make Plumier only generate `/<directories>/<controller name>` without method name.

Try experimenting with the route decorator. Remove the double quote become `@route.get()` and save the file. Notice in the VSCode integrated terminal the generated route will become `GET /api/todo/all` (method name `all` included in the route). 

Without double quote means the decorator will only override the http method without skipping the method name. Refer to [route generation cheat sheet](route-generation-cheat-sheet) for more information.

`offset` and `limit` parameter will automatically bound with the query string. For example if you provided `/api/todo?offset=50&limit=50` then the `limit` parameter will populated with 50 and `offset` parameter will populated with 50.

Both parameter is optional and provided with default value. So if we provided `/api/todo?offset=50` the `offset` parameter will got 50 and the `limit` parameter will populated with its default value 50.

`all` method call generic repository `find` method and passed `{ deleted: false}`. Its mean we only take all records that has `deleted` column `false`.

### Get Todos by ID

```typescript
@route.get(":id")
get(id: number) {
    return this.repo.findById(id)
}
```

Above code will generate route `GET /api/todo/:id`. `@route.get(":id")` is a relative route (route that is not started with `/`) so it will replace the method name with `/:id`.

The generated route `/api/todo/:id` will bound the `:id` parameter with the `id` parameter of the `get` method. Means if we provided `/api/todo/10` the `id` parameter will populated with 10.

The `get` method call `findById` method of generic repository, it will return single todo records based on provided id. In our current todo app this method will not be used, but we still provided it for future requirement.

### Add New Todos

```typescript
@route.post("")
save(data: Todo) {
    return this.repo.add(data)
}
```

Above code is used to add new todo using POST request. New things on above code vs previous methods is the parameter binding, its called [model binding](https://github.com/ktutnik/plumier/wiki/parameter-binding#model-binding). The `data` parameter will automatically bound with the POST Body.

Plumier received POST body of type JSON or Url Encoded, It will automatically converted into `Todo` domain, all its properties will populated / converted into appropriate data type based on property type. 

We will get deeper explanation when testing restful service on the next section.

### Modify Todo by ID

```typescript
@route.put(":id")
update(id: number, @val.partial(Todo) data: Partial<Todo>) {
    return this.repo.update(id, data)
}
```

Above code used to modify todo by specified ID. New things on the code above is the `@val.partial(Todo)` decorator. The decorator means it tells Plumier validator to make all the properties of `Todo` class is optional. So it will be able to set any of the property without getting required error.

### Delete Todo by ID

The `delete` has no special differ than previous method so we will not discussed it here. 

# Testing Restful Service
We are now ready to test our restful service. We will use [httpie](https://httpie.org) to test our new created restful api. httpie is a multi platform command line http client seems like curl but simpler. Go grab and install it based on your operating system.

### Adding todos
We will start testing adding some todo to database by calling `POST /api/todo` and provided some post body.

Make sure the project started by execute `$ yarn start` command on the VSCode integrated terminal.

Next, still in the VSCode integrated terminal add new terminal by clicking big plus icon on the top right. 

![add terminal](images/01-add-new-terminal.png)

Like we mention before, restful service already hosted at `http://localhost:8000` so we test our restful service using that url. 

Execute code below on the VSCode integrated terminal:

```bash
$ http :8000/api/todo title="Buy 5 milks"
```

Above code will send a POST method with specific post body. POST command is optional in httpie as long as we provided data which used assignment sign. From above code it look for the `title="Buy 5 milks"` which uses assignment sign which mean its a POST body. 

`http://localhost` is also optional, we only need to define the port `:8000` httpie will understand that it `http://localhost:8000`

Add more data to the restful api, try also experiment with the `complete` property like below:

```bash
$ http :8000/api/todo title="Buy 5 milks" completed="TRUE"
```

Above code will create todo that already completed. `TRUE` value will automatically converted into boolean like we specified on our `Todo` domain. Other value convertible to boolean are: `"ON", "OFF", "YES", "NO", "TRUE", "FALSE", 1, 0` case insensitive 

### Testing Validation 
We didn't specify any validation explicitly, but Plumier already done some basic validation implicitly. 

Try executing bad command below:

```bash
$ http :8000/api/todo title="Buy 5 milks" completed=123456
```

Above code will return http status 400 (bad request) because we provided a numeric value for a boolean property. It also response a validation message below

```json
[
    {
        "messages": [
            "Unable to convert \"123456\" into Boolean"
        ],
        "path": [
            "data",
            "completed"
        ]
    }
]
```

Try anohter bad command below

```bash
$ http :8000/api/todo title="Buy 5 milks" otherProp="lorem ipsum dolor sit amet"
```

Above code will executed successfully with response status 200, but the `otherProp` property sanitized (excluded) properly from the `Todo` domain. 


### Getting todos
We get list of todos by using `GET /api/todo`, execute command below ont he VSCode integrated terminal

```bash
$ http :8000/api/todo
```

Above code will return list fo added todos that previously added. 

### Modify Todo
We wil try modify added todo using `PUT /api/todo/:id`, we will need an ID of specific todo that will be updated. You can get them by executing `$ http :8000/api/todo` command.

Try executing command below:

```bash
$ http PUT :8000/api/todo/<id> title="Put mimi in the cage"
```

Change `<id>` with appropriate id you like. 

Try executing command below:

```bash
$ http PUT :8000/api/todo/<id> completed="TRUE"
```

Above code will executed successfully even we only provided `complete` property. Plumier will not complain about the missing `title` because we already provided `@val.partial(Todo)` decorator on the appropriate parameter, its mean all properties of `Todo` domain is optional.

# Adding More Validation
Our restful api already work like expected, except one thing, we specified the length of `title` column in the schema migration is 64 bytes. So submitting `title` with string longer than 64 characters will cause internal server error 500.

To fix that we need to add length validation on our domain like below:

```typescript
@domain()
export class Todo extends DomainBase {
    constructor(
        @val.length({ max: 64 }) 
        public title: string,
        @val.optional()
        public completed?: boolean
    ) { super() }
}
```

`@val.length({max: 64})` above the `title` property will make sure the length of the string provided will be validated before controller executed.

If provided string longer than 64, Plumier will response with http status 422 (Unprocessable Entity) with response message:

```json
[
    {
        "messages": [
            "Invalid length"
        ],
        "path": [
            "data",
            "title"
        ]
    }
]
```

If you don't like the validation message returned, you can specify it your self on the decorator like below:

```typescript
@val.length({max: 64, message: "Provided string is longer than 64 characters" })
```

# Debugging Restful Service
Project starter already provided with VSCode launch configuration for convenient. On this section we will try to debug our Restful service even it work fine.

Make sure the project started, go to VSCode debug workbench and select Debug Server from the dropdown, then click the green play button like picture below

![debug](images/01-debug-workbench.png)

Navigate to `todo-controller.ts` file and place break point inside `all` and `save` method, by clicking on the space area to the left of the source line number, like picture below

![debug](images/01-break-point.png)

Open VSCode integrated terminal and add new terminal, then execute code below:

```bash
$ http :8000/api/todo
```

Code above will request a GET http handled by `all` method, watch the process will be stopped on the break point like picture below

![debug](images/01-process-stopped.png)

Try experimenting with step over, step in and step out command on the debug toolbar. 

Try execute command below to make process goes to `save` method

```bash
$ http :8000/api/todo title="Buy 4K TV"
```

Process will stop inside `save` method properly.

Click red stop button to disconnect debugger. Keep in mind that disconnecting debugger will keep the process running, you can connect/disconnect debugger many time as you like.

# Program UI
UI project `packages/ui` created using [crate-react-app](https://github.com/facebook/create-react-app). It already setup with required packages. 

This project will be created as simple as possible and we will use react hooks for simplicity.

Currently react hooks not officially available yet, we need to use `@next` version (`16.8.0-alpha.1`) of react to be able to use hooks.

Starter project already provided the latest version of `react` and `react-dom` package (`16.7.0`) so we need to update it.

From VSCode integrated terminal execute command below:

```bash
$ yarn workspace ui add react@next react-dom@next
```

Next version of react and react-dom will be added to `package.json`.

### Program tsx 
Take a look back to the [Project Description](#project-description), our TODO app contains 1 textbox input and one table. 

Open `packages/ui/src/App.tsx` file and write code below:

```jsx
import "./App.css"

import React from "react"

function App() {
  return (
    <div className="container">
      <table>
        <thead>
          <tr>
            <td colSpan={3}>
              <input type="text" className="add-todo" placeholder="Something to do? type here..." />
            </td>
          </tr>
        </thead>
        <tbody>
          <tr key="1">
            <td className="check">
              <input type="checkbox" />
            </td>
            <td>Lorem ipsum dolor sit amet</td>
            <td className="delete">
              <a href="javascript:void(0)">Delete</a>
            </td>
          </tr>
        </tbody>
      </table>
    </div>
  );
}

export default App;
```

Above code is mark up of our TODO App, its simply created using html table. Text box input placed in side table head, table body will contain the list of todos.

### Styling
Go back to the browser and check if our modification affected. For a moment our UI look messy, we will add style to position the table at the center.

Open `App.css` erase all of its content because we don't need them anymore. 

Write code below to move the container of the table into the center of the area.

```css
.container {
  width: 800px;
  margin: 40px auto;
}

@media(max-width: 800px){
  .container {
    width: auto;
  }
}
```

Above code will make table container stay at the center of the area with widh 800 pixel. We also added media query for screen size lower than 800 pixel the container will fit the width of the browser area.

Next we will style the table, put code below at the bottom of `App.css`

```css
table {
  width: 100%;
}
/* row line */
td {
  padding: 8px 0;
  border-bottom: 1px solid #ddd;
}
/* checkbox column size */
td.check {
  width: 10px;
}
/* delete column size */
td.delete {
  width: 50px;
}
/* by default delete hyperlink is not visible */
td.delete a {
  display: none;
}
/* delete hyperlink only visible when hover the row */
tr:hover td.delete a {
  display: inline;
}
```

Code above is quite simple and straight forward with appropriate comment on each selector.

Next we will style the text input, write code below at the bottom of `App.css`

```css
input[type=text] {
  font-size: 16px;
  box-sizing: border-box;
  width: 100%;
  border: none;
}
input[type=text]:focus {
  outline: none;
}
```

Above code will remove textbox border, and also make its width fill the table header width.

Go back to the browser and now our TODO app look better.

![after styling](images/01-after-styling.png)

# Program UI Logic
We now ready to add some logic to our UI, Starter project added `axios` on the `package.json` to access our restful service at `http://localhost:8000`.

Project starter also added `proxy` to the restful service `http://localhost:8000` so we can access restful service using relative url from UI.

### Import Domain 
The same as our server project, we also use `Todo` domain in our UI. 

```typescript
import { Todo } from "core"
```

By using shared domain between UI and Server we provided reusability which has some benefit:
* DRY: Less code to write, less redundant code
* Modular: One location when adding/removing domain property.

### Loading Todos
Next we add logic to load todos in our UI, previously we already test our restful service using httpie.

Go to `App.tsx` file and add code below inside `App` function.

```typescript
const [todoList, setTodoList] = useState<Todo[]>([])

const refresh = () => {
  axios.get<Todo[]>("/api/todo")
    .then(x => {
      if (x.status === 200) {
        setTodoList(x.data)
      }
    })
    .catch(x => console.error(x))
}

useEffect(() => {
   refresh()
}, [])
```

Take a look at the [complete source](https://github.com/ktutnik/plumier-sql-react-starter/blob/tutorial-01-simple-todo/packages/ui/src/App.tsx) code of `App.tsx` if you confused where to put the snippet.

Above code will load todo from `/api/todo` and pouplate the `todoList` state. Notice that we used relative url instead of absolute url `http://localhost:8000/api/todo`. 

`useState` provided generic function to specify the type of the state. Above code we use `useState<Todo[]>([])` it means we specify that the type of `todoList` is array of `Todo`. and `setTodoList` only receive of type array of `Todo`. 

Next we need to modify the table body, create table rows using `todoList` state.

```jsx
<tbody>
  {
    todoList.map(x => <tr key={x.id}>
      <td className="check">
        <input checked={x.completed} type="checkbox" />
      </td>
      <td >{x.title}</td>
      <td className="delete">
        <a href="javascript:void(0)">Delete</a>
      </td>
    </tr>)
  }
</tbody>
```

Above code showing that we loop through table row `tr` and bind `Todo` property to appropriate element.

Notice that because we specified `todoList` data type previously, VSCode can provide proper autocomplete (intellisense) on the todo list item like picture below:

![intellisense](images/01-intellisense.png)

If we mistyped the `Todo` property, VSCode will spot the issue immediately like picture below

![mistype](images/01-mistype-title.png)

### Program Rendering Completed Todos
From project description, completed todo should rendered with strike through text decoration, we need to add some class to the appropriate table row so we can style completed todos using css.

```jsx
<tbody>
  {
    todoList.map(x => <tr key={x.id}>
      <td className="check">
        <input checked={x.completed} type="checkbox" />
      </td>
      <td className={x.completed ? "completed" : ""}>{x.title}</td>
      <td className="delete">
        <a href="javascript:void(0)">Delete</a>
      </td>
    </tr>)
  }
</tbody>
```

Above code showing we add condition to the table row using trinary `className={x.completed ? "completed" : ""}`. So when the appropriate todos is completed the appropriate table row will has `complete` class.

Now we can add styling on the `App.css` file for above logic

```css
td.completed {
  text-decoration: line-through;
  color: rgba(0, 0, 0, 0.5)
}
```

### Program Add Todo 
Next we add logic to save (add) todos by submit POST request to `/api/todo`. We will use controlled component by adding `onChange` event and bind value with state. 

Before modify the text input markup, we need to add one more state to store the text input value. And create event handler when enter key pressed.

```typescript
const [title, setTitle] = useState("")

const saveTodo = (e: React.KeyboardEvent<HTMLInputElement>) => {
  if (e.key === "Enter") {
    axios.post("/api/todo", { title })
      .then(x => {
        refresh()
        setTitle("")
      })
      .catch(x => console.error(x))
  }
}
```

Modify the text input markup like below

```typescript
<input type="text" className="add-todo" 
    placeholder="Something to do? type here..."
    onChange={x => setTitle(x.currentTarget.value)}
    value={title} 
    onKeyUp={saveTodo}/>
```

For a moment all request error will be printed to the console, we will add more informative error message (validation error, conversion error etc) on the next tutorial.

### Program Delete Todo
Next we add logic to delete todo, we will add click handler on the delete hyperlink and send delete request to `/api/todo`.

Before program the delete logic we need to attach the current id to each delete hyperlink.

```jsx
<a data-id={x.id} href="javascript:void(0)" onClick={deleteTodo}>Delete</a>
```

We add `data-id` attribute to the delete hyperlink so we can identify which todo should be deleted from inside the click handler.

```typescript
const deleteTodo = (e: React.MouseEvent<HTMLAnchorElement>) => {
  const id = e.currentTarget.dataset.id
  if (!confirm("Are you sure?")) return
  axios.delete(`/api/todo/${id}`)
    .then(() => refresh())
    .catch(x => console.error(x))
}
```

Code above showing that we used `e.currentTarget.dataset.id` to get the `data-id` of clicked hyperlink.

### Program Completed Todo
Previously we already program the logic of how to render the completed todo. Next we will program change the complete state by clicking checkbox. The trick will be the same as delete todo by using `data-id`.

```jsx
<input checked={x.completed} onChange={checkTodo} data-id={x.id} type="checkbox" />
```

The logic of `checkTodo` is like below

```typescript
const checkTodo = (e: React.ChangeEvent<HTMLInputElement>) => {
  const id = e.currentTarget.dataset.id
  axios.put(`/api/todo/${id}`, { completed: e.currentTarget.checked })
    .then(() => refresh())
    .catch(x => console.error(x))
}
```

Clicking each checkbox will send PUT request to `/api/todo/<id>` then the todo list state will be refreshed to get the new update.

# Debugging UI
Before we start debugging UI, we need to install [Debugger for Chrome](https://marketplace.visualstudio.com/items?itemName=msjsdiag.debugger-for-chrome) VSCode extension. 

![debugger](images/01-install-chrome-debugger.png)

### Start Debugging
Make sure the application already started, then from the debugger workbench select Debug UI and click the green play button.

Put break point anywhere you like on the `App.tsx` file, for example put break point inside `deleteTodo`.

Go to the browser and delete a todo, watch process will stop inside `deleteTodo` handler.

# Next Tutorial
Next tutorial we will cover more advanced scenario such as: Middleware, Authorization, Social Login etc. 