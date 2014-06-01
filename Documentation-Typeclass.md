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