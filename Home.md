![entangler-db logo](https://github.com/kojiy7214/entangler-db/wiki/image/logo_s.png)
#### pure javascript realtime distributable oo-db for Node.js

## Tiny, Ultra Fast and Flexible
"entangler-db" gives you a flexible way to store your objects by its nature,
and it has a tiny foot print, so you can embed into your applications.
Tiny also means it consumes very small storage, compared to its competitors.
And the query works ultra fast.
Check out the comparison to other database products.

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

  hello(){
    console.log("My first Document class!")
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


## What is OO-DB?
While "entagler-db" is based on NoSql principle, like Mongo DB, it is also an
"Object Oriented DB".
"entagler-db" stores not only data, but class information as well. You can store
objects as it is, and restore it back as original class-based object.

```
// Creating objects as "documents", then it will be automatically inserted into
// "entangler-db"
let my_document_object = new MyDocumentClass();

// Save global ID so you can claim your object back
let my_global_id = my_document_object.gid;

// Now get your object back
let claimed_my_document = entagler.get(my_global_id);

// Your object is back in life
claimed_my_document.hello();  // > My first Document class!
```

## Understanding How "entagler-db" Stores "documents"
### Basic Structure
"entangler-db" stores documents in flat structure, it is like storing every
"documents" in one-big-table.  So you never have to mind "which collection?"
when you query "entagler-db".

![flat description](https://github.com/kojiy7214/entangler-db/wiki/image/flat.png)


### Using Tags to Organize Your "documents"
Yet it gives you a way to organize your "documents" with tags.
Tags work like virtual table.  You can limit your query to specific tag and join
tags.
If you want to organize your "documents" according to its class, you can do it
instantly by extending your class based on TaggedDocument.

![tags description](https://github.com/kojiy7214/entangler-db/wiki/image/tags.png)
