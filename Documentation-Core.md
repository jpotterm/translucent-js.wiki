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


## reverse(xs)

##### Types

`xs` :: Array  
`return` :: Array

##### Description

Reverses `xs`.


## reduce(f, accumulator, xs)

##### Types

`f` :: binary Function  
`accumulator` :: Any  
`xs` :: Array  
`return` :: Any

##### Description

Reduce `xs` from left to right using the binary function `f` and the starting value of `accumulator`. `tlc.reduce(f, z, [x1, x2, x3])` is equivalent to `f(f(f(z, x1), x2), x3)`.


## reduceRight(f, accumulator, xs)

##### Types

`f` :: binary Function  
`accumulator` :: Any  
`xs` :: Array  
`return` :: Any

##### Description

Like `tlc.reduce` but goes from right to left. `tlc.reduceRight(f, z, [x1, x2, x3])` is equivalent to `f(x1, f(x2, f(x3, z)))`.


## compose(...fs)

##### Types

`...fs` :: Functions  
`return` :: Function

##### Description

Compose `...fs`. `tlc.compose(f1, f2, f3)(x)` is equivalent to `f1(f2(f3(x)))`.


## pipeline(...fs)

##### Types

`...fs` :: Functions  
`return` :: Function

##### Description

Like `tlc.compose` but in the opposite order. `tlc.pipeline(f1, f2, f3)(x)` is equivalent to `f3(f2(f1(x)))`.


## flip(f)

##### Types

`f` :: binary Function  
`return` :: binary Function

##### Description

Reverses the order of `f`'s arguments.