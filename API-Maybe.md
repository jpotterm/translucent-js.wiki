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