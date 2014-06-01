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


## memoize(f)

##### Types

`f` :: Function  
`return` :: Function

##### Description

Returns a new function that behaves exactly like `f` except that its arguments are cached. So if the memoized function is called repeatedly with the same arguments `f` will only be called the first time. Every time after that, the cached value will be returned.

Argument equality is determined by the hashing function which is `JSON.stringify`.


## memoizeBy(hasher, f)

##### Types

`hasher` :: hash Function  
`f` :: Function  
`return` :: Function

##### Description

Like `tlc.memoize` but lets you specify a custom hashing function instead of `JSON.stringify`.


## not(x)

##### Types

`x` :: Boolean  
`return` :: Boolean

##### Description

Returns the logical negation of `x`.


## Operators

The following operators are functions that can be accessed on the `tlc.op` object. For example: `tlc.op["+"](1, 2)`.

* +
* -
* *
* /
* ===
* <
* <=
* >
* >=
* []

This is useful because JavaScript operators are not first class. For example, this allows you do to:

```javascript
tlc.reduce(tlc.op["+"], 0, [1, 2, 3]); // 6
```

There are also flipped versions of these operators (except the ones that are commutative) in the corresponding `tlc.fop` object. As a rule of thumb, you will generally use `tlc.fop` for partial application. For example:

```javascript
tlc.filter(tlc.fop["<"](3), [1, 2, 3]); // [1, 2]
```


## extend(x, y)

##### Types

`x` :: Object  
`y` :: Object  
`return` :: Object

##### Description

Returns an object that has all the keys/values of both `x` and `y`. If `x` and `y` have the same key then it will use `y`'s value.



## addInstance(type, implementation)

##### Types

`type` :: Type  
`implementation` :: Object  
`return` :: Undefined

##### Description

Add an instance of a type class. `implementation` is an object with whose values are functions.


## getInstance(type)

##### Types

`type` :: Type  
`return` :: Function

##### Description

Return the implementation associated with `type`.


## callInstance(type, fname, args)

##### Types

`type` :: Type  
`fname` :: String  
`args` :: Array  
`return` :: Any

##### Description

Calls the function with name `fname` from the implementation associated with `type`.