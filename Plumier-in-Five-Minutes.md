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


Above snippet will host a simple REST API service `GET /hello/index` and listen to port 8000. It uses simple convention routing which by default will generate controller method into `GET` route. When requested using http client it simply returned JSON `{ "message", "Hello world!" }`. 
Example above showing that Controller manually registered on `WebApiFacility`, by default Plumier will look into `controller/` directory and traverse through all classes that is named end with `Controller`.

> Its recommended to start Plumier project using `plumier-starter` cli for better project template and code separation. 

## Routing 
Plumier provided flexible routing by using decorator. It also uses directory structure to generate routes so it provided good code separation.

```typescript
// file: controller/api/v1/animal-controller.ts
export class AnimalsController {
    @route.get()
    list(offset:number, limit:number=50){
        // implementation
    }
}
```

Controller above will generate route below

```
GET /api/v1/animals/list?offset=0&limit=<optional>
```

Above controller showing that Plumier provided convention over configuration by generating route based on directory name, controller name, action name and parameters name.

Controller separation by using directory is good and straight forward when you want differentiate between your UI controller and API controller by directory or even between your API controller based on their version.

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

Above routing configuration used to create Restful api, it will generate routes below:

```
GET     /animals?offset=0&limit=<optional>
GET     /animals/:id 
POST    /animals
PUT     /animals/:id 
DELETE  /animals/:id 
```

Take a look at the complete [cheat sheet](route-generation-cheat-sheet) on how to configure routes. It can be configured for more complex routing such as [nested Restful api](route-generation-cheat-sheet#example-nested-restful-api)


## Type Converter
Plumier has its own [dedicated reflection library](https://github.com/plumier/tinspector), that make it aware about design type and reflection. By using those reflection library Plumier can provide data conversion from request input into proper data type implicitly without further configuration.

```typescript
export class AnimalsController {
    @route.get("")
    list(offset:number, limit:number=50){
        console.log("Type of offset:", typeof offset)
        console.log("Type of limit:", typeof limit)
    }
}
```

By using controller above, if we provided request `GET /animals?offset=0&limit=25`, controller will print: 

```
Type of offset: number
Type of limit: number
```

Below is more example of type conversion provided by Plumier, we modify our previous restful api like below:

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
    save(data:Animal){
        console.log("Type of name:", typeof data.name)
        console.log("Type of birthDate:", data.birthDate.constructor.name)
        console.log("Type of isDeceased:", typeof data.isDeceased)
    }
}
```

Above code is restful api for `POST /animals`, `save` method uses `Animal` domain which an ES6 class that uses parameter properties. `@domain()` decorator is required for TypeScript to provided a design type reflection. If we provided below POST request using controller above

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

## Parameter Binding
