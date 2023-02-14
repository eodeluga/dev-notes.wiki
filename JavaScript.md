# JavaScript

## Pass by reference

If you assign an object to variable a and then assign a new variable b to a, any change made to b affects a

````
const a = {
    one: 1,
    two: 2,
};

const b = a;

b.one = 4;

console.log(a.one);
// 4