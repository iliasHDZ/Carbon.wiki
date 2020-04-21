# _abstract_ Instance

Every object in Carbon is inherited from the Instance. _abstract_ means that it cannot be created.
## Properties

### _string_ **ClassName**
This shows from which class an object is.

### _string_ **Name**
This is used to identify an object.

### _Instance_ **Parent**
This is the object above this object in the hierarchy.

## Functions
( Functions are run like this: object:FunctionName() )

### _void_ **Destroy()**
This deletes all the objects children and removes itself from the hierarchy.

### _Instance[]_ **GetChildren()**
This return a table of objects that are below this object.

