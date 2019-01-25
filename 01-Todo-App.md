In this tutorial we will created a simple TODO app using Plumier, SQL and ReactJS. There will be 3 main part on this tutorial:

1. Create core project that will contains shareable domain that can be used by UI and Server
2. Create simple restful service using Plumier for TODO app. Uses [knex](https://knexjs.org/) for data access that can target many databases. And use schema migration to proper version control the database schema.
3. Create simple UI for TODO app which calls the restful service provided by Plumier. For simplicity and future support we use the new react hook feature.

# Project Description
We will create the simplest TODO App so someone with basic understanding can follow this tutorial.

TODO App has one textbox input to submit the todo. Submitting todo done by pressing enter.

Todo can be completed by clicking checkbox at the left. Completed todo will be stroke through.

Todo can be deleted using delete hyperlink on the right (only visible when hover the todo item). Deleted todo will not visible on the list.

The UI will be like below:

![todo app](../images/01-todo-app.png)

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

Basic react app will be launch in the browser with url `http://localhost:3000`. Server side also running in different port `http://localhost:8000` which will provided restful service, that will we program later. 

To connect the react app with the server side, the project already setup the `proxy` to the server side on the UI  `package.json`

# Add Domain Object
Domain object is representation of business entity in our code base. You can think the Domain is a set of data that will be saved to database to represent the Todo object.

In Plumier app, Domain is a data contract that will be shared by the UI and the Server which provide type safety to prevent mistype of domain member.

From the Project Description section, TODO App only has one domain which has member:

```javascript
Todo {
    title: string,
    completed: boolean
}
```

We can add more general domain member that is database related such as id, timestamp, delete flag etc. All those members already provided by the project starter in the `DomainBase` class inside `packages/core/src/domain` directory. So we only need to extends that domain in our new Todo domain. 

```typescript
@domain()
export class Todo extends DomainBase {
    constructor(public title: string, public completed: boolean) { 
        super() 
    }
}
```

Above is our Todo domain, its a POJO class which has 2 parameter properties.

> If you come from Java or .Net world, you might wonder why use Class for a data contract instead of interface.
> 
> The fact is in TypeScript interface will be erased after transpile, its impossible for Plumier to get metadata information such as interface name, member name, member data type etc, which will be used for further process such as validation, type conversion, parameter binding etc.

