## cloneObject(x)

##### Types

`x` :: Object  
`return` :: Object

##### Description

Returns a copy of `x`.


## extend(x, y)

##### Types

`x` :: Object  
`y` :: Object  
`return` :: Object

##### Description

Returns an object that has all the keys/values of both `x` and `y`. If `x` and `y` have the same key then it will use `y`'s value.


## prop(propertyName, obj)

##### Types

`propertyName` :: String  
`obj` :: Object  
`return` :: Any

##### Description

Accesses the specified property of the object. `tlc.prop(propertyName, obj)` is equivalent to `obj[propertyName]`.

##### Example

If you have an array of DOM elements, `xs`, and you want to get their offset widths you can do the following.

```javascript
tlc.map(tlc.prop("offsetWidth"), xs); // [132, 493, ...]
```

## propCall(propertyName, args, obj)

##### Types

`propertyName` :: String  
`args` :: Array  
`obj` :: Object  
`return` :: Any

##### Description

Calls the specified property of the object. `tlc.propCall(propertyName, [arg1, arg2, ...], obj)` is equivalent to `obj[propertyName](arg1, arg2, ...)`.

##### Example

If you have an array of DOM elements, `xs`, and you want to get only the ones that have children, you can do the following.

```javascript
tlc.filter(tlc.propCall("hasChildNodes", []), xs);
```