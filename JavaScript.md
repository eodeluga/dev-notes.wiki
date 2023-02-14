# JavaScript

## Objects are assigned / passed by reference

If you assign an object to a variable (**a**), then assign **a** to a new variable (**b**), any change made to **b** affects **a** too.

````
const a = {
    one: 1,
    two: 2,
};

const b = a;

b.one = 4;

console.log(a.one);
// 4
````

You can make changes to an object by assigning the object and those changes to a new object using ````Object.assign()````