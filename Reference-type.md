Let's introduce the primitive type:
primitive type are strings, boolean, integers, null, undefined. The reference type is not a primitive type, they are not defined by the programming languages as in the primitive types. The reference type is defined by the programmer.
Reference type is object or array.

```
var object1 = {value: 10};

var object2 = object1; // here the reference
```

In the above example, the object1 will be stored in a memory address, the object2 will reference to the same location.

So, if we change the value of object1, the object2 will have the same value of object1:

```
var object1 = {value: 10};
var object2 = object1;
console.log(object2.value); // output 10;

object1.value = 15;
console.log(object2); // output 15;
```