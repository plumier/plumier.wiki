

Custom validator can be created using `@val.custom` decorator, you can wrap the `@val.custom` inside a function and make a new validator decorator, and provide logic on the Validator function callback. Validator function signature is like below:

```typescript 
(value: string, ctx:Context) => Promise<string | undefined>
```

* `value` is the current value that will be validated. value will always of type string
* `ctx` the Koa context of current request
* return value: return error message if not valid, or return `undefined` for valid value.

### Example
For example we will create an age restriction validator which restrict only 18+ age allowed.

```typescript
import { val } from "@plumjs/plumier";

export function is18plus(){
    return val.custom(async val => parseInt(val) < 18 : "Should greater than 18 years old" : undefined)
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
