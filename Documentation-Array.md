# Array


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