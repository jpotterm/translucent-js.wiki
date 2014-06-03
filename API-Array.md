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


## concat(xs, ys)

##### Types

`xs` :: Array  
`ys` :: Array  
`return` :: Array

##### Description

Returns an array containing all the elements of `xs` and then all the elements of `ys`.


## reverse(xs)

##### Types

`xs` :: Array  
`return` :: Array

##### Description

Reverses `xs`.


## reduce(f, initVal, xs)

##### Types

`f` :: binary Function  
`initVal` :: Any  
`xs` :: Array  
`return` :: Any

##### Description

Reduce `xs` from left to right using the binary function `f` and the starting value of `initVal`. `tlc.reduce(f, z, [x1, x2, x3])` is equivalent to `f(f(f(z, x1), x2), x3)`.


## reduceRight(f, initVal, xs)

##### Types

`f` :: binary Function  
`initVal` :: Any  
`xs` :: Array  
`return` :: Any

##### Description

Like `tlc.reduce` but goes from right to left. `tlc.reduceRight(f, z, [x1, x2, x3])` is equivalent to `f(x1, f(x2, f(x3, z)))`.


## filter(p, xs)

##### Types

`p` :: boolean Function  
`xs` :: Array  
`return` :: Array

##### Description

Return an Array of all `xs` for which `p` returns `true`.


## find(p, xs)

##### Types

`p` :: boolean Function  
`xs` :: Array  
`return` :: Any

##### Description

Return the first element of `xs` for which `p` returns `true`. Otherwise return `undefined`.


## findIndex(p, xs)

##### Types

`p` :: boolean Function  
`xs` :: Array  
`return` :: Integer

##### Description

Return the index of the first element of `xs` for which `p` returns `true`. Otherwise return `undefined`.


## group(xs)

##### Types

`xs` :: Array  
`return` :: 2-dimensional Array

##### Description

Group consecutive and equal elements of `xs` into sub-arrays.

##### Example

```javascript
tlc.group([1, 1, 2, 3, 3, 3]); // [[1, 1], [2], [3, 3, 3]]
```


## groupBy(eq, xs)

##### Types

`eq` :: boolean Function  
`xs` :: Array  
`return` :: 2-dimensional Array

##### Description

Like `group` but lets you specify an equality function.


## minimum(xs)

##### Types

`xs` :: Array  
`return` :: Number

##### Assertions

`xs` is not empty.

##### Description

Returns the minimum element of `xs`.


## maximum(xs)

##### Types

`xs` :: Array  
`return` :: Number

##### Assertions

`xs` is not empty.

##### Description

Returns the minimum element of `xs`.


## sum(xs)

##### Types

`xs` :: Array  
`return` :: Number

##### Description

Returns the sum of all the elements of `xs`.


## product(xs)

##### Types

`xs` :: Array  
`return` :: Number

##### Description

Returns the product of all the elements of `xs`.


## length(xs)

##### Types

`xs` :: Array  
`return` :: Integer

##### Description

Returns the length of `xs`.


## transpose(xss)

##### Types

`xss` :: 2-dimensional Array  
`return` :: 2-dimensional Array

##### Description

Returns `xss` with the rows and columns swapped.

##### Example

```javascript
tlc.transpose([[1, 2, 3], [4, 5, 6]]); // [[1, 4], [2, 5], [3, 6]]
```


## zip(xs, ys)

##### Types

`xs` :: Array  
`ys` :: Array  
`return` :: 2-dimensional Array

##### Description

Returns a 2-dimensional array where the i<sup>th</sup> array contains the i<sup>th</sup> element of `xs` and `ys`. This is a special case of `tlc.transpose`.

##### Example

```javascript
tlc.zip([1, 2, 3], [4, 5, 6]); // [[1, 4], [2, 5], [3, 6]]
```


## zipWith(f, xs, ys)

##### Types

`f` :: Function  
`xs` :: Array  
`ys` :: Array  
`return` :: Array

##### Description

Like `tlc.zip` except that you can specify a custom function `f` to combine the elements.

##### Example

```javascript
tlc.zipWith(tlc.op['+'], [1, 2, 3], [4, 5, 6]); // [5, 7, 9]
```


## sort(xs)

##### Types

`xs` :: Array  
`return` :: Array

##### Description

Sorts `xs`.


## sortBy(compare, xs)

##### Types

`compare` :: comparison Function  
`xs` :: Array  
`return` :: Array

##### Description

Like `tlc.sort` except allows you to specify a custom comparison function.


## flatten(xss)

##### Types

`xss` :: 2-dimensional Array  
`return` :: Array

##### Description

Flattens a 2-dimensional array into a 1-dimensional array.

##### Example

```javascript
tlc.flatten([[1, 2], [3, 4]]); // [1, 2, 3, 4]
```


## and(xs)

##### Types

`xs` :: Array of Booleans  
`return` :: Boolean

##### Description

Returns `true` if all booleans in `xs` are `true`. Otherwise returns `false`.


## or(xs)

##### Types

`xs` :: Array of Booleans  
`return` :: Boolean

##### Description

Returns `true` if there is at least one boolean in `xs` which is `true`. Otherwise returns `false`.


## some(p, xs)

##### Types

`p` :: boolean Function  
`xs` :: Array  
`return` :: Boolean

##### Description

Returns `true` if there is at least one element in `xs` for which `p` returns `true`. Otherwise returns `false`.


## every(p, xs)

##### Types

`p` :: boolean Function  
`xs` :: Array  
`return` :: Boolean

##### Description

Returns `true` if `p` returns `true` for every element in `xs`. Otherwise returns `false`.


## contains(item, xs)

##### Types

`item` :: Any  
`xs` :: Array  
`return` :: Boolean

##### Description

Returns `true` if `xs` contains `item`. Otherwise returns `false`.



## range(start, stop, [step])

##### Types

`start` :: Integer  
`stop` :: Integer  
`step` :: Integer (optional)  
`return` :: Array

##### Description

Returns an array of integers starting at `start` and increasing by `step` until `stop` is reached. The `step` argument defaults to `1`.


## intersperse(sep, xs)

##### Types

`sep` :: Any  
`xs` :: Array  
`return` :: Array

##### Description

Returns an array with `sep` in between each of the elements of `xs`.

##### Example

```javascript
tlc.intersperse(0, [1, 2, 3]); // [1, 0, 2, 0, 3]
```