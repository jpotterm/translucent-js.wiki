## unique(xs)

`xs` :: Array  
`return` :: Array

Removes duplicate elements from `xs`.


## uniqueBy(eq, xs)
`eq` :: boolean Function  
`xs` :: Array  
`return` :: Array

Like `tlc.unique` but lets you specify a custom equality function `eq`.


## union(xs, ys)

`xs` :: Array  
`ys` :: Array  
`return` :: Array

Returns an array combining elements of `xs` and `ys` but removing duplicates.


## unionBy(eq, xs, ys)

`eq` :: boolean Function  
`xs` :: Array  
`ys` :: Array  
`return` :: Array

Like `tlc.union` but lets you specify a custom equality function `eq`.


## intersect(xs, ys)

`xs` :: Array  
`ys` :: Array  
`return` :: Array

Returns and array with the elements that are in both `xs` and `ys`.


## intersectBy(eq, xs, ys)

`eq` :: boolean Function  
`xs` :: Array  
`ys` :: Array  
`return` :: Array

Like `tlc.intersect` but lets you specify a custom equality function `eq`.