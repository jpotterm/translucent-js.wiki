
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


## flip(f)

##### Types

`f` :: binary Function  
`return` :: binary Function

##### Description

Reverses the order of `f`'s arguments.


## apply(f, args)

##### Types

`f` :: Function  
`args` :: Array  
`return` :: Object

##### Description

Calls `f` with `args` as its arguments and returns whatever `f` returns.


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