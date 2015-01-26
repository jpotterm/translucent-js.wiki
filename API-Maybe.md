* [Maybe(hasValue, [value])](#maybehasvalue-value)
* [isJust(maybe)](API Maybe#isjustmaybe)
* [isNothing(maybe)](API Maybe#isnothingmaybe)
* [maybe(defaultValue, f, maybe)](API Maybe#maybedefaultvalue-f-maybe)
* [fromMaybe(defaultValue, maybe)](API Maybe#frommaybedefaultvalue-maybe)
* [catMaybes(xs)](API Maybe#catmaybesxs)
* [mapMaybe(f, xs)](API Maybe#mapmaybef-xs)

## Maybe(hasValue, [value])

##### Types

`hasValue` : Boolean  
`value` : Any (only required if hasValue)  
`return` : Maybe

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


## isJust(maybe)

`isJust : Maybe a -> Boolean`

##### Types

`maybe` : Maybe  
`return` : Boolean

##### Description

Return true if `maybe` is a `Just`. Otherwise, return false.


## isNothing(maybe)

`isNothing : Maybe a -> Boolean`

##### Types

`maybe` : Maybe  
`return` : Boolean

##### Description

Return true if `maybe` is a `Nothing`. Otherwise, return false.


## maybe(defaultValue, f, maybe)

`maybe : a -> (a -> b) -> Maybe a -> b`

##### Types

`defaultValue` : Any  
`f`: Function  
`maybe`: Maybe  
`return` : Any

##### Description

If `maybe` is a `Just`, return the application of `f` to its value. Otherwise, return `defaultValue`.


## fromMaybe(defaultValue, maybe)

`fromMaybe : a -> Maybe a -> a`

##### Types

`defaultValue` : Any  
`maybe`: Maybe  
`return` : Any

##### Description

If `maybe` is a `Just`, return its value. Otherwise, return `defaultValue`.


## catMaybes(xs)

`catMaybes : [Maybe a] -> [a]`

##### Types

`xs` : Array of Maybes  
`return` : Array

##### Description

Removes all `Nothing`s from `xs` and unwraps all `Just`s. So `[Nothing, Just 1, Just 2]` will become `[1, 2]`.


## mapMaybe(f, xs)

`mapMaybe : (a -> Maybe b) -> [a] -> [b]`

##### Types

`f` : Function returning a Maybe  
`xs` : Array of Maybes  
`return` : Array

##### Description

Maps `f` over `xs` and then `catMaybes`.