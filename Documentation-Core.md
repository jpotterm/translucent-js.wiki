## toArray(xs)

##### Types

`xs` :: Array-like  
`return` :: Array

##### Description

Convert an array-like object to a native JavaScript array.


## cloneArray(xs)

##### Types

`xs` :: Array  
`return` :: Array

##### Description

Make a copy of `xs`.


## curry(f, [arity])

##### Types

`f` :: Function  
`arity` :: Integer (optional)  
`return` :: Function

##### Description

Curry `f`. The returned function will wait until `arity` arguments have been passed before calling `f`. If `arity` is not specified it defaults to the number of arguments that `f` takes.

##### Example

```javascript
function plus(x, y) {
    return x + y;
}

var plus = tlc.curry(plus);
var plus1 = plus(1);
plus1(2); // 3
```


## apply(f, args)

##### Types

`f` :: Function  
`args` :: Array  
`return` :: Object

##### Description

Calls `f` with `args` as its arguments and returns whatever `f` returns.


## concat(xs, ys)

##### Types

`xs` :: Array  
`ys` :: Array  
`return` :: Array

##### Description

Returns an array containing all the elements of `xs` and then all the elements of `ys`.


## partial(f, ...args)

##### Types

`f` :: Array  
`...args` :: Any  
`return` :: Function

##### Description

Returns `f` partially applied to `...args`.

##### Example

```javascript
function plus(x, y) {
    return x + y;
}

var plus1 = tlc.partial(plus, 1);
plus1(2); // 3
```
