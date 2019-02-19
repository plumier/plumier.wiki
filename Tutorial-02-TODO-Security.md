This tutorial is the second part of Plumier SQL React tutorial series:
1. [Create simple TODO App](tutorial-01-simple-todo-app)
2. Add security on TODO App

On this tutorial we will discussed more advanced stuff then previous tutorial, it will cover:

1. Create token based authentication using `jsonwebtoken` 
2. Migrate database schema match the new requirements
3. Securing resource (route) based on user role 
4. Securing data using parameter authorization

We will use our previous project created in tutorial 1 and add more requirements. You can download our previous project from [here](https://github.com/plumier/plumier-sql-react-starter/archive/tutorial-01-simple-todo.zip)

# Project Description

Our previous TODO App v 1.0 already running and working great, now we will add more advanced features and bump version into v2.0. The major change will be add authentication and authorization, so our Todo app can add todos based on login user. The complete added features are:
- Add authentication function, user can login to our Todo app to add todos
- There are public todo and private todo
- There are 2 type of user roles Admin and User
- Add default user for admin during installation, later it can be disabled.
- All todo created using V1.0.0 become public and not associated with user
- Public todo will be visible to all users including non login user
- When user login to the app, public and private todo visible, text input to create todo visible
- Checkbox create public/private todo (at the right of the input text box)
- List of users (this menu only visible by admin)
- Admin can set other user as Admin
- Admin can disabled other Admin

You can download the full source code of the project from [here](https://github.com/plumier/plumier-sql-react-starter/archive/tutorial-02-todo-security.zip)

# Create Domain
Based on the new requirements, we will need to add more domains to our Todo App they are: User domain to represent the user of our App. User Claims domain represent the current login user. And we will need to modify our previous Todo domain and add association to User.

### Add User Domain
We will add the simplest user domain to our Todo App, user will be login using email so the email will be mandatory and unique. The compete User domain is like below:

```typescript
export type UserRole = "Admin" | "User";

@domain()
export class User extends DomainBase {
    constructor(
        @val.email()
        @val.length({ max: 64 })
        public email: string,

        @val.length({ max: 64 })
        public displayName: string,

        @val.length({ max: 64 })
        public password: string,

        @val.length({ max: 10 })
        public provider: "Local" | "Facebook" | "Google",

        @val.length({ max: 10 })
        public role: UserRole
    ) { super() }
}

```

We defined `User` domain using parameter properties like usual, the fields quite straightforward. `provider` defined for future support of social login, for now we hardcode provider to `Local`. 

We also defined type alias `UserRole` because we will reuse it in other location.

### User Claim Domain
User claim is representation of current login user that will be signed with json web token. We will add as few as information on this domain because it will be opaque to end user.

```typescript
@domain()
export class LoginUser {
    constructor(
        public userId: number,
        public role: UserRole
    ) { }
}
```

Above we only add `userId` and `role` information to the domain. `role` field is required by Plumier for authorization process. Check [authorization setup](authorization#setup) documentation for more info.

### Modify Todo Domain
Some modification needed on `Todo` domain defined on v1.0. On v2.0 todo will be associated with user and it can be set to public or private. 

```typescript
@domain()
export class Todo extends DomainBase {
    constructor(
        @val.length({ max: 64 })
        public title: string,

        @val.length({ max: 10 })
        public visibility: "Public" | "Private",

        @val.optional()
        public userId?:number,

        @val.optional()
        public completed?: boolean
    ) { super() }
}
```

We added `visibility` and `userId` field on above `Todo` domain. We set `userId` as optional because it could be null for todos created on v1.0. `userId` field marked as `@val.optional()` because when adding todo user don't need to specify `userId` because it will be filled with current login userId inside controller. 

# DB Migration from v1.0 to 2.0
Our Todo App v1.0 already running online, now we added more requirements to it which require database schema modification. By using migration tool we will provided a programmatic way to migrate our current database schema into the new version. 

By providing DB Migration will make schema modification easy and consistent for local development (if you working with some team mate they can just execute migration to update the schema), and for production deployment.

Keep in mind DB Migration is as important as other part of application logic, its also require intensive testing to make sure the deployment process work like expected.

> Before modifying migration on specific version on local development, you must do rollback into previous version to prevent unexpected migration error.

### Add user migration 
First step on our v2.0 db migration is adding User migration. Add a new file inside `packages/server/db/migrations` named `v2.0.0_security.ts` and type code below:

```typescript
export async function up(knex: Knex): Promise<any> {
    return knex.transaction(trx => {
        return trx.schema
            .createTable("User", t => {
                baseTable(t, trx)
                t.string("email", 64)
                t.string("displayName", 64)
                t.string("password", 128)
                t.string("provider", 10)
                t.string("role", 10)
            })
    })
};

export async function down(knex: Knex): Promise<any> {
    return knex.transaction(trx => {
        return trx.schema
            .dropTable("User")
    })
};
```

We add new table named `User` with appropriate columns match with properties defined on `User` domain. 

### Seed Default Admin
Next we need to add default user with Admin role, so after installation we can set some users as Admin. Todo that we use knex seed to add default user.

Navigate to file `packages/server/db/seeds/seeds.ts` and add default user under the comment `//add seeds here`:

```typescript
addIfNotExists<User>("User", { email: "admin@todo.app" }, async () => ({
    email: "admin@todo.app",
    displayName: "Admin",
    password: await bcrypt.hash("123456", 10)
}))
```

We used predefined function `addIfNotExists` to add user into database and make sure its not add them twice.

### Modify Todo Schema 
The next step is we need to modify the `Todo` table created previously on v1.0 and add some new columns. 
1. Add association to `User` table
2. Add new `visibility` column.

To do that, we need to add more logic on our v2.0 migration file like below:

```typescript
//add association to user
//add visibility column
.alterTable("Todo", t => {
    t.bigInteger("userId").unsigned().references("id").inTable("User")
    t.string("visibility", 10)
})
//add default value Public to visibility column
.then(x => trx("Todo").update({ visibility: "Public" }))
```

If you are confuse where to put the code go see the full [source code](plumier-sql-react-starter/packages/server/db/migrations/v2.0.0_security.ts) for clarity.

Above code will alter `Todo` table and add `userId` column for association and add `visibility` column. Next we add default value for `visibility` column for all records created using v1.0

### Testing Migration
Like mentioned before, we must test our db migration intensively to make sure our deployment go smoothly. 

To test our db migration, enter following code on the VSCode integrated terminal

```bash
$ yarn workspace server migrate:latest
```

Above code will migrate our database schema from v1.0 to v2.0. Check from your database client and check if `User` and `Todo` table added and populate with default values defined on the migration script.

Try testing migration from an empty database. Delete all tables including `_kex_migrations` and `_knex_migrations_lock` and then run the migration script, and check if database schema created correctly.

# Modify Server Configuration 
Project starter comes with default YAML configuration, it also provided interface for type safety. You can find this interface inside `packages/server/src/config.ts` file.

Next we need to add configuration to store JWT Secret which will be used to signed and verify the JWT token. To do that we need to add new property inside `Config` interface inside `config.ts` file so we will get type safety and VSCode intellisense properly.

```typescript
export interface Config {
    dbUri:string,
    jwtSecret:string //<--- new
}
```

Now we ready to add configuration in the `config.yaml` file. Navigate to `packages/server/config.yaml` and change configuration like below:

```yaml
jwtSecret: "n3gWaps?GZx2PDgmNZd4btGxv86B9hnW9LSBAJpVMqweSCq79K35PK3P%4tc$*mQ+MnNBYfkEFR?6bnz^^4w43@3@NzAn7aRs&S3YqGG$U-%Aezz!4GAQfbM@3WpcqDP"
```

Random string above generated using online [password generator](https://passwordsgenerator.net/) to easily get random string.

# Add Dependencies
Project setup and configuration is ready, now we ready to add packages that we need from NPM Registry. For server side we will need two more packages which is `jsonwebtoken` to sign and verify JWT and `bcrypt` to hash user password.

You can use more advanced hashing package such as `argon2` for more security against brute force. But on this example we will stick on the `bcrypt`.

Go to VSCode integrated terminal and enter command below

```bash
$ yarn workspace server add jsonwebtoken @types/jsonwebtoken bcrypt @types/bcrypt
```

# Generate User Controller
Project starter comes with a simple npm script to generate controller. You can check the logic inside `scripts/generate-controller.ts` and it uses EJS file template inside `scripts/template/controller.ejs`. It can be used to generate controller based on provided domain name. 

We already created `User` domain, so now we will generate `UserController` using generate script. 

Open VSCode integrated terminal and enter code below

```bash
$ yarn gen:controller User
```

Above code will create a new file in `packages/server/src/controller/api/user-controller.ts`. The new created controller will serve Restful API on `/api/user` with verbs `POST`, `PUT`, `GET`, `DELETE`.

# Testing User API


# Create Custom Validator
explain about how to create custom validator on Plumier, and how to create separate logic validator and why do we need them
### Create Unique Email Validator 

# Auth Controller 
### Extends Generic Repository
### Create Controller
Explain about "Name Binding" on `login` method because we don't need to add domain for trivial parameter

# Enable Security Facility
### Add Route Authorization

# Testing Server

# Advanced Security
Explain possibility to hack data by setting `role` etc.
### Modify Domains
### Testing Parameter Authorization


