In this tutorial we will created a simple TODO app using Plumier, SQL and ReactJS. There will be 3 main part on this tutorial:

1. Create core project that will contains shareable domain that can be used by UI and Server
2. Create simple restful service using Plumier for TODO app. Uses [knex](https://knexjs.org/) for data access that can target many databases. And use schema migration to proper version control the database schema.
3. Create simple UI for TODO app which calls the restful service provided by Plumier. For simplicity and future support we use the new react hook feature.

# Project Description
We will create the simplest TODO App so someone with basic understanding can follow this tutorial.

TODO App has one textbox input to submit the todo. Submitting todo done by pressing enter. Todo text should not longer than 64 characters.

Todo can be mark as completed by clicking checkbox at the left. Completed todo will be stroke through.

Todo can be deleted using delete hyperlink on the right (only visible when hover the todo item). Deleted todo will not visible on the list.

The UI will be like below:

![todo app](images/01-todo-app.png)

You can download the complete source code of the project [here](https://github.com/ktutnik/plumier-sql-react-starter/tree/tutorial-01-simple-todo)

# Prerequisite
To be able to successfully create the app you need to install software below:
* [NodeJS](https://nodejs.org/en/download/) version 10+ (required)
* [VSCode](https://code.visualstudio.com/download) (recommended)
* [Yarn](https://yarnpkg.com/lang/en/docs/install) (required)

# Project Setup
We will use [Plumier SQL React Basic Starter](https://github.com/ktutnik/plumier-sql-react-starter) for easier setup the project. It already setups:

* Monorepo using yarn workspace
* Project setup for Core, Server and UI
* Predefined npm script to start and build project.
* Predefined VSCode launch script to debug server or UI.

Refer to the [project readme file](https://github.com/ktutnik/plumier-sql-react-starter/blob/master/README.md) for more information

### Setup
Start by [download the project starter](https://codeload.github.com/ktutnik/plumier-sql-react-starter/zip/master), extract to directory you like and open with VsCode.

Open VSCode integrated terminal and install dependencies by enter command below:

```
$ yarn install
```

Start the project using predefined npm script

```
$ yarn start
```

Basic react app will be launch in the browser with url `http://localhost:3000`. Server side also running in different port `http://localhost:8000` which will provided restful service, that we will program later. 

To connect the react app with the server side, the project already setup the `proxy` to the server side on the UI  `package.json`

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

We can add more general domain member that is database related such as id, timestamp, delete flag etc. All those members already provided by the project starter in the `DomainBase` class inside `packages/core/src/domain.ts` directory. So we only need to extends that domain in our new Todo domain. 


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

Above is our Todo domain, its contains 2 parameter properties. The other properties such as id, timestamp and deleted flag provided by `DomainBase` class.

> If you come from Java or .Net world, you might wonder why use Class for a data contract instead of interface.
> 
> The fact is in TypeScript interface will be erased after transpile, its impossible for Plumier to get metadata information such as domain name, property name, property data type etc, which will be used for further process such as validation, type conversion, parameter binding etc.

### Properties vs Parameter Properties
On above todo domain, we used parameter properties. Parameter properties is a constructor parameter that has public modifier which automatically treated as property. 
Using parameter properties is best practice when we enable `strict:true` in the `tsconfig.file`. Because non optional property can't be set null.
`@domain()` decorator on our domain class is required when we define properties using parameter properties. Its inform Plumier to treat all domain parameter as properties.

If you prefer to use regular properties, you need to at least decorate each properties using a decorator, you can use noop decorator (decorator that does nothing) like below:

```typescript
import {decorate} from "tinspector"
import {val} from "@plumjs/core"

@domain()
export class Todo extends DomainBase {
    @decorate({})
    public title: string, 
    @val.optional() 
    public completed?: boolean

    constructor(title:string){
        this.title = title;
    }
}
```

`@decorate({})` decorator is a noop decorator, its only decorate properties to give Plumier the meta data information, because after transpile properties will be erased.

Keep in mind that we still need to define a constructor to provide default value of the properties.

### Optional Validation
Plumier treat all domain properties as required, if we post empty value on specific property, Plumier will return http status code 422 with validation error information. To skip checking property as `required` we can add `@val.optional()` decorator on the appropriate property.

The `completed` property will get its own default value on the SQL table that we will define later on the schema migration. So we skip checking validation by adding `@val.optional()` decorator.

# Schema Migration
Schema migration is good solution to version control our database schema, it is part of continuous delivery which provide automatic schema modification (and rollback) during deployment.

Just keep going for now, we will discuss about the benefit of schema migration on the next tutorial after we added more requirement to our TODO App.

### Migration File
[knex](https://knexjs.org/) provided schema migration to version control our database schema. The project starter already provide setup for knex schema migration for convenient.

Go to `packages/server/migrations/v1.0.0_initial.ts`. This is our initial database schema for version 1.0.0. Add the following code for `up` and `down` function.

```typescript
export async function up(knex: Knex): Promise<any> {
    return knex.schema
        .createTable("Todo", t => {
            baseTable(t, knex)
            t.string("title", 256)
            t.boolean("completed").defaultTo(false)
        })
};

export async function down(knex: Knex): Promise<any> {
    return knex.schema
        .dropTable("Todo")
};
```

Remember that we add `@val.optional()` decorator on our `completed` properties of Todo domain, here we defined default value to `false` on each record created.

We also call `baseTable()` function which is provided by the project starter to setup columns of the `DomainBase` class.

### Execute Migration
Create an empty MySQL database named `Todo` using PHP My Admin or other MySQL client.

Modify database uri in server config file in `packages/server/config.yaml` like below:

```yaml
dbUri: "mysql://<user>:<password>@<server>/todo"
```

Change appropriately on the `<user>` `<password>` and `<server>` example:

```yaml
dbUri: "mysql://root:123456@localhost/todo"
```

Starter project provided npm script to execute the migration, defined in `packages/server/package.json`

Enter below command on the VSCode integrated terminal to execute the migration:

```
$ yarn workspace server migrate:latest
```

Check using MySQL client app (PHP My Admin or other) if our `Todo` table created properly with some column setup. If you using terminal client the table schema will be like below:

![schema](images/01-table-schema.png)

# Program Restful Service


# Validation