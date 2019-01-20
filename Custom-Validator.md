

Custom validator can be created using [tinspector](https://github.com/ktutnik/tinspector) `decorateParameter` with type `ValidatorDecorator` 

```typescript 
interface ValidatorDecorator {
    type: "ValidatorDecorator",
    validator: ValidatorFunction,
    name: string
}
```

* `type` required, to specify the name of the decorator
* `validator` required, the implementation of the validation 
* `name` required, name of the validator

Validator function signature is like below:

```typescript 
(value: string, ctx:Context) => Promise<string | undefined>
```

* `value` is the current value that will be validated. value will always of type string
* `ctx` the Koa context of current request
* return value: return error message if not valid, or return `undefined` for valid value.

### Example
For example we will validate if provided Age should more than 18 years.

```typescript
import { ValidatorDecorator } from "@plumjs/core";
import { decorateParameter } from "tinspector";

export function is18plus(){
    return decorateParameter(<ValidatorDecorator>{
        type: "ValidatorDecorator",
        name: "my-validator:18+",
        validator: async val => parseInt(val) < 18 : "Should greater than 18 years old" : undefined
    })
}
```

Then you can use our new validator like below:

```typescript
@domain()
class User {
    constructor(
        @is18Plus()
        public age:number
    ){}
}
```

The `ctx` parameter of the validator function useful when you need to validate value that require request context parameter such as `body`, `params` etc.
