This tutorial is the second part of Plumier SQL React tutorial series:
1. [Create simple TODO App](tutorial-01-simple-todo-app)
2. Add security on TODO App

On this tutorial we will discussed more advanced stuff then previous tutorial. This tutorial will cover:

1. Create token based authentication using `jsonwebtoken` 
2. Securing resource (route) based on user role 
3. Securing data using parameter authorization
4. Explain about benefit of schema migration



# Project Description

Our previous TODO App v 1.0 already running and working great
Now we will add features on v2.0 (Major change)
Add security to TODO App:
- There are public todo and private todo
- Create default user named: "Public User"
- All todo created using V1.0.0 become public and owned by "Public User"
- When not login, all public todo visible
- There is a "Sign In" and "Sign Up" button
- When login, public and private todo visible, text input to create todo visible
- Checkbox create public/private todo (at the right of the input text box)
- List of users (this menu only visible by admin)

# Create Domain
### Add User Domain
### Modify Todo Domain
- Add todo owner
- Add visibility (public/private)

# DB Migration from v1.0 to 2.0
Explain benefit of migration when our app evolve.
Explain when to add new migration version vs add to current migration version

> Before modifying migration on specific version, you MUST rollback one version before to prevent unexpected migration error.

### Add user migration 
### Seed default user (Public User)
### Modify DB Schema on v1.0

# Modify Server Configuration 
modify config.yaml
### Adding JWT Secret
### Generate Secrete 
Use https://passwordsgenerator.net/ 

# Add Dependencies
add jsonwebtoken, bcrypt

# Enable Security Facility

# User Controller
### Generate Controller Script
### Add Route Access By Role
### Add Unique Validator

# Auth Controller 
### Extends Generic Repository
### Create Controller
Explain about "Name Binding" on `login` method because we don't need to add domain for trivial parameter

# Testing Server

# Securing Columns
Explain possibility to hack data by setting `role` etc.


