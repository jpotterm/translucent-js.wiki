Table of contents:
* [test](#test)

## filter(p, xs)

`p` :: boolean Function  
`xs` :: Array  
`return` :: Array

Return an Array of all `xs` for which `p` returns `true`.


## find(p, xs)

`p` :: boolean Function  
`xs` :: Array  
`return` :: Object

Return the first element of `xs` for which `p` returns `true`. Otherwise return `undefined`.


## test

## findIndex(p, xs)

`p` :: boolean Function  
`xs` :: Array  
`return` :: Integer

Return the index of the first element of `xs` for which `p` returns `true`. Otherwise return `undefined`.


## group(xs)

`xs` :: Array  
`return` :: 2-dimensional Array

Group consecutive and equal elements of `xs` into sub-arrays.

Example:

```javascript
tlc.group([1, 1, 2, 3, 3, 3]); // [[1, 1], [2], [3, 3, 3]]
```


## groupBy(eq, xs)

`eq` :: boolean Function  
`xs` :: Array  
`return` :: 2-dimensional Array

Like `group` but lets you specify an equality function.


## minimum(xs)

`xs` :: Array  
`return` :: Number

Returns the minimum element of `xs`.


## maximum(xs)

`xs` :: Array  
`return` :: Number

Returns the minimum element of `xs`.


## sum(xs)

`xs` :: Array  
`return` :: Number

Returns the sum of all the elements of `xs`.


## product(xs)

`xs` :: Array  
`return` :: Number

Returns the product of all the elements of `xs`.


## length(xs)

`xs` :: Array  
`return` :: Integer

Returns the length of `xs`.


## transpose(xss)

`xss` :: 2-dimensional Array  
`return` :: 2-dimensional Array

Returns `xss` with the rows and columns swapped.

Example:

```javascript
tlc.transpose([[1, 2, 3], [4, 5, 6]]); // [[1, 4], [2, 5], [3, 6]]
```


## zip(xs, ys)

`xs` :: Array  
`ys` :: Array  
`return` :: 2-dimensional Array

Returns a 2-dimensional array where the i<sup>th</sup> array contains the i<sup>th</sup> element of `xs` and `ys`. This is a special case of `tlc.transpose`.

Example:

```javascript
tlc.zip([1, 2, 3], [4, 5, 6]); // [[1, 4], [2, 5], [3, 6]]
```