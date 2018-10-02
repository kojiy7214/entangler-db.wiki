![entangler-db logo](https://github.com/kojiy7214/entangler-db/wiki/image/logo_s.png)
#### pure javascript realtime distributable oo-db for Node.js

## Quick Start
Using entangler-db is as easy as using other npm modules. Install it and import
it.

```
cd your_project_folder

npm install entagler-db
```
```
// DataBase class
const entangler = require("entangler-db").entangler;
// DataBase Document class
const Document = require("entangler-db").Document;

// Your Document class
class MyDocumentClass extends Document{
  constructor(){
    super();
    this.a = "A";
    this.b = "B";
  }
}
```
Extending your class based on Document class, gives serializable and distributable
at realtime ability instantly.

## What is Realtime?
Changes made to your Document based objects (in short, "documents") are reflected
 across every connected client device, as well as other entagler-db instances.
When you create "documents" unique global id will be assigned to every object.
EntanglerDB will find live "documents" with same global id across all devices
and servers, and sync them automatically.

![realtime description](https://github.com/kojiy7214/entangler-db/wiki/image/realtime.png)


##   
