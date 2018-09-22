Plumier added support for file upload using multi part form data using [busboy](https://github.com/mscdex/busboy), Saved file name randomly generated using [sortid](https://github.com/dylang/shortid).

Plumier file upload doesn't scan through all of incoming request instead it only parse request on controller code.

## Enable The Functionality
By default file upload is not enabled, use `FileUploadFacility` to enable it.

```typescript
import Plumier from "@plumjs/plumier"
import { join } from "path"

const plum = new Plumier()
plum.set(new FileUploadFacility({ uploadPath: join(__dirname, "./upload") }))
```

## Bind File Parser
To be able to get the uploaded files you need to bind the file parser on the action parameter

```typescript

export class ImageController {
    @route.post()
    async upload(@bind.file() parser: FileParser) {
        const files = await parser.parse()
        //files store information about uploaded files
    }
}
```
