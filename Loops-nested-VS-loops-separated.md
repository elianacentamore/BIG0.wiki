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
//O(a*b)
//O(1) - Space Complexity
```
The above code corresponds to 0(n^2). 
It's a bad solution.


We could convert the first array into an object and then loops in the second array to find the common element:
```
function containsCommonItem2(arr1, arr2) {
  // loop through first array and create object where properties === items in the array
  // can we assume always 2 params?

  let map = {};
  for (let i=0; i < arr1.length; i++) {
    if(!map[arr1[i]]) {
      const item = arr1[i];
      map[item] = true;
    }
  }
  // loop through second array and check if item in second array exists on created object. 
  for (let j=0; j < arr2.length; j++) {
    if (map[arr2[j]]) {
      return true;
    }
  }
  return false
}

//O(a + b) Time Complexity
//O(a) Space Complexity
```
