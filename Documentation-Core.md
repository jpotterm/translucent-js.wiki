## toArray(xs)

`xs` :: Array-like Object  
`return` :: Array

Convert an array-like object to a native JavaScript array.


## cloneArray(xs)

`xs` :: Array  
`return` :: Array

Make a copy of `xs`.


## curry(f, [arity])

`f` :: Function  
`arity` :: Integer (optional)  
`return` :: Function

Curry `f`. The returned function will wait until `arity` arguments have been passed before calling `f`. If `arity` is not specified it defaults to the number of arguments that `f` takes.

Example:

```javascript
function plus(x, y) {
    return x + y;
}

var plus = tlc.curry(plus);
var plus1 = plus(1);
plus1(2); // 3
```
