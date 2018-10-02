
Custom parameter binding can be created easily by using custom decorator. Plumier provided `decorateParameter` function for easily create a parameter decorator

Example below we will create parameter binder for ip address (instead of using `@bind.request("ip")`)


```typescript
import {decorateParameter} from "@plumjs/reflect"

export function ip(){
    return decorateParameter(<BindingDecorator>{ 
        type: "ParameterBinding", 
        process: ctx => ctx.request.ip
    })
}
```

The main logic of parameter binding is in the `process` method of `BindingDecorator` which is a call back function with signature:

```typescript
process: (context:Koa.Context) => any
```

To use the `ip` decorator above is like below:

```typescript
export class AnimalController {
    @route.get()
    save(@ip() ipAddress:string){

    }
}
```