Plumier is a NodeJS REST API framework which created on top of Koa and uses TypeScript language. Plumier is battery included framework designed to be fast, flexible and unopinonated.

## Framework
Simplest Plumier application consists of two parts: controller and entry point. Entry point is the Plumier startup application that will host the REST API and controller is the handler of http request.

```typescript
import Plumier, { WebApiFacility } from "plumier"

class HelloController {
    index(){
        return { message: "Hello world!" }
    }
}

new Plumier()
    .set(new WebApiFacility({ controller: HelloWorldController }))
    .initialize()
    .then(koa => koa.listen(8000))
    .catch(er => console.error(er))
```


Above snippet will host a simple REST API service `GET /hello/index` and listen to port 8000. It uses simple routing by convention which by default will generate controller method into `GET` route. When requested using http client it simply returned JSON `{ "message", "Hello world!" }`. 
Example above showing that Controller manually registered on `WebApiFacility`, by default Plumier will look into `controller/` directory and traverse through all classes that is named end with `Controller`.

> Its recommended to start Plumier project using `plumier-starter` which provided some ready to use starter with some best practices. 

## Routing 
Plumier provided flexible routing by using decorator. It also uses directory structure to generate routes to provided better code separation.

```typescript
// file: controller/api/v1/animal-controller.ts
export class AnimalsController {
    @route.get()
    list(offset:number, limit:number=50){
        // implementation
    }
}
```

Controller above will generate into route below

```
GET /api/v1/animals/list?offset=0&limit=<optional>
```

Above controller showing that Plumier provided convention over configuration by generating route based on directory name, controller name, action name and parameters name.

Controller separation by using directory is good and straight forward to differentiate between UI controller, API controller and API version.

Plumier provided flexible routing configuration that can be used to create routes with restful best practice.

```typescript
export class AnimalsController {
    @route.get("")
    list(offset:number, limit:number=50){
        // implementation
    }

    @route.get(":id")
    get(id:number){
        //implementation
    }

    @route.post("")
    save(data:Animal){
        //implementation
    }

    @route.put(":id")
    update(id: number, data:Animal){
        //implementation
    }

    @route.delete(":id")
    update(id: number){
        //implementation
    }
}
```

Above routing configuration used to create restful api, it will generate routes below:

```
GET     /animals?offset=0&limit=<optional>
GET     /animals/:id 
POST    /animals
PUT     /animals/:id 
DELETE  /animals/:id 
```

Notice that the different between `@route.get()` and `@route.get("")`. the string parameter passed into the route method has various meaning: [relative override](route-generation-cheat-sheet#relative-route-override), [absolute override](route-generation-cheat-sheet#absolute-route-override) and [ignore override](route-generation-cheat-sheet#ignore-action-name)

Take a look at the complete [cheat sheet](route-generation-cheat-sheet) on how to configure routes. It also can be used for more complex routing such as [nested restful api](route-generation-cheat-sheet#example-nested-restful-api)


## Type Converter
Plumier has its own [dedicated reflection library](https://github.com/plumier/tinspector), that make it aware about TypeScript type annotation and reflection. By using those reflection library Plumier can provide data conversion from request data into proper data type implicitly without further configuration.

```typescript
export class AnimalsController {
    @route.get("")
    list(date:Date, offset:number, limit:number=50){
        console.log("Type of date:", typeof date.constructor.name)
        console.log("Type of offset:", typeof offset)
        console.log("Type of limit:", typeof limit)
    }
}
```

By using controller above, if we provided request `GET /animals?date=2017-12-3&offset=0&limit=25`, controller will print: 

```
Type of date: Date
Type of offset: number
Type of limit: number
```

Below is more example of type conversion using POST request, we modify our previous restful api like below:

```typescript
@domain()
export class Animal {
    constructor(
        public name:string,
        public birthDate:Date,
        public isDeceased:boolean
    ){}
}

export class AnimalsController {
    @route.post("")
    save(animal:Animal){
        console.log("Type of name:", typeof animal.name)
        console.log("Type of birthDate:", animal.birthDate.constructor.name)
        console.log("Type of isDeceased:", typeof animal.isDeceased)
    }
}
```

Above code is restful api for `POST /animals`, `save` method uses `Animal` domain as its parameter. `Animal` class is a regular ES6 class that uses parameter properties. `@domain()` decorator is required for TypeScript to provided a design type reflection. 

If we provided below POST request using controller above

```bash
curl --header "Content-Type: application/json" \
  --request POST \
  --data '{ "name": "Mimi", "birthDate":"2017-12-4", "isDeceased": "true" }' \
  http://localhost:8000/animals/save
```

Above curl request we provided `string` values for `birthDate` and `isDeceased` and Plumier wil convert to proper data type. Above request will print:

```
Type of name: string
Type of birthDate: Date
Type of isDeceased: boolean
```

Refer to [converter documentation](converters) for more information about Plumier type conversion.

## Parameter Binding
Plumier provided parameter binding to bind request data into method parameters, and provided convention that is easy to read and testable.

Plumier supported various type of parameter binding: [decorator binding](parameter-binding#decorator-binding), [name binding](parameter-binding#name-binding), [model binding](parameter-binding#model-binding). 

```typescript
@domain()
export class Animal {
    constructor(
        public name:string,
        public birthDate:Date,
        public isDeceased:boolean
    ){}
}

export class AnimalsController {
    @route.post("")
    save(animal:Animal){
        //implementation
    }
}
```

Above controller is from our previous example, it uses model binding to bound request body into `animal` parameter. Plumier also provided name binding, it useful when request body only have a few properties and you don't want to declare a domain for them.

```typescript
export class AuthController {
    @route.post()
    login(userName:string, password:string){
        //implementation
    }
}
```

Above controller uses name binding to bound request body part into separate parameters without having to declare any domain. Issuing request to controller above using curl is like below

```bash
curl --header "Content-Type: application/json" \
  --request POST \
  --data '{ "userName": "mimi", "password":"secret" }' \
  http://localhost:8000/auth/login
```

Using above request `userName` and `password` from request body will automatically bound to `userName` and `password` parameter. 

> If you confused on why `animal` parameter bound to the whole request body but `userName` and `password` bound to request body properties, you can check into documentation about [name binding](parameter-binding#name-binding), [model binding](parameter-binding#model-binding) and their [behavior](parameter-binding#behavior)

Plumier also provided parameter binding using `@bind` decorator. Example we can bind request header to the controller parameter like below:


```typescript
export class TestController {
    @route.get()
    get(@bind.header() header:any){
        //implementation
    }
}
```

Or if you used provided JWT Token authentication you can bind current login user like below

```typescript
export class TestController {
    @route.get()
    get(@bind.user() user:any){
        //implementation
    }
}
```

Benefit of using parameter binding is make code simpler, readable and easy to test because its make controller free from request object. Read the full documentation about parameter binding [here](parameter-binding)

## Validator



