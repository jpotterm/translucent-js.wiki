## Maybe(hasValue, [value])

##### Types

`hasValue` :: Boolean  
`value` :: Any (only required if hasValue)  
`return` :: Maybe

##### Typeclass Instances

* Functor
* Monad
* Applicative

##### Description

Create a Maybe.

A Maybe with `hasValue = true` and `value = 1` will be described in the documentation as `Just 1`. A Maybe with `hasValue = false` will be described as `Nothing`.

##### Example

```javascript
var exists = new tlc.Maybe(true, 1);
var doesNotExist = new tlc.Maybe(false);

tlc.map(tlc.op["+"](1), exists); // Just 2
tlc.map(tlc.op["+"](1), doesNotExist); // Nothing
```


## catMaybes(xs)

`catMaybes : [Maybe a] -> [a]`

##### Types

`xs` :: Array of Maybes  
`return` :: Array

##### Description

Removes all `Nothing`s from `xs` and unwraps all `Just`s. So `[Nothing, Just 1, Just 2]` will become `[1, 2]`.


## mapMaybe(f, xs)

`mapMaybe : (a -> Maybe b) -> [a] -> [b]`

##### Types

`f` :: Function returning a Maybe  
`xs` :: Array of Maybes  
`return` :: Array

##### Description

Maps `f` over `xs` and then `catMaybes`.