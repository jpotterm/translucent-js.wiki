## Adding an Instance of a Typeclass

A good example of making a type an instance of a typeclass is the Maybe type built in to Translucent. It is defined as:

```javascript
function Maybe(isNull, value) {
    this.isNull = isNull;
    this.value = value;
};
```

Then if you wanted to make `Maybe` an instance of the Functor typeclass, you would define a map function for it:

```javascript
function maybeMap(f, maybe) {
    return maybe.isNull ? maybe : new Maybe(false, f(maybe.value));
}
```

And then you would register it with Translucent:

```javascript
tlc.addInstance(Maybe, {map: maybeMap});
```


## List of Typeclasses

Translucent defines the following typeclasses (shown with the functions that must be defined in order to implement them):

* Applicative
    * pure(type, value)
    * ap(maybeF, maybeX)
* Contravariant
    * contramap(f, contravariant)
* Functor
    * map(f, functor)
* Monad
    * unit(type, value)
    * bind(monad)
    * liftM(f, ...monads)
* Monoid
    * mempty(type)
    * mappend(x, y)
    * mconcat(xs)


## Defining Your Own Typeclass

It's easy to define your own typeclass. Just define a functions for that typeclass that use `tlc.callInstance`. For example, Translucent's Functor typeclass is implemented like:

```javascript
function map(f, functor) {
    return tlc.callInstance(functor.constructor, "map", arguments);
}
```

A typeclass function usually just calls whichever function is registered for a type.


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