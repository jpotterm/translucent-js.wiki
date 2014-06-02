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


## callInstance(type, functionName, args)

##### Types

`type` :: Type  
`functionName` :: String  
`args` :: Array  
`return` :: Any

##### Description

Calls the function with name `functionName` from the implementation associated with `type`.