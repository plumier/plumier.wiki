This tutorial is the second part of Plumier SQL React tutorial series:
1. [Create simple TODO App](tutorial-01-simple-todo-app)
2. Add security on TODO App

On this tutorial we will discussed more advanced stuff then previous tutorial, it will cover:

1. Create token based authentication using `jsonwebtoken` 
2. Securing resource (route) based on user role 
3. Securing data using parameter authorization
4. Migrate database schema match the new requirements

We will use our previous project created in tutorial 1 and add more requirements.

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

> Before modifying migration on specific version on local development, you must do rollback to previous version to prevent unexpected migration error.

### Add user migration 
### Seed Default Admin
### Testing Migration
### Modify Todo Schema 

# Modify Server Configuration 
modify config.yaml
### Adding JWT Secret
### Generate Secrete 
Use https://passwordsgenerator.net/ 

# Add Dependencies
add jsonwebtoken, bcrypt

# User Controller
### Generate Controller Script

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


