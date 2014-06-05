## addInstance(type, implementation)

##### Types

`type` :: Type  
`implementation` :: Object  

##### Description

Add an instance of a type class. `implementation` is an object with whose values are functions.

Note: this function has side effects.


## getInstance(type)

`getInstance : a -> Maybe b`

##### Types

`type` :: Type  
`return` :: Maybe Function

##### Description

Return the implementation associated with `type`.

Note: this function is not referentially transparent. Its output can be changed when `tlc.addInstance` is called.


## getInstanceFunc(type, functionName)

`getInstanceFunc : a -> String -> Maybe b`

##### Types

`type` :: Type  
`functionName` :: String  
`return` :: Maybe Function

##### Description

Get the function with name `functionName` from the implementation associated with `type`.

Note: this function is not referentially transparent. Its output can be changed when `tlc.addInstance` is called.