When we looking for a solution, we must have clear the problem and the signature of a function (inputs accepted, return type).

Problem:

We have two arrays

```
var array = [1,2,3,4];
var array2 = [2,5,6,7];
```

For these arrays, we have to find the common elements, in this case it's 2.
The first easiest solution is to have a for nested:

```
function commonElements(array1, array2) {
   for (....) {
     for (...) {}
   }
}
```
The above code corresponds to 0(n^2). 
It's a bad solution.


We could convert the first array into an object and then loops in the second array to find the common element:




