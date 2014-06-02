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

To get an array of the offset widths of all paragraph elements on the page you can do the following.

```javascript
var ps = document.getElementsByTagName('p');
tlc.map(tlc.prop("offsetWidth"), ps); // [132, 493, ...]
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

To get the string representation of all elements on the page that have the class "test" you can do the following.

```javascript
var tests = document.getElementsByClassName('test');
tlc.map(tlc.propCall("toString", []), tests); // ["[object HTMLParagraphElement]", "[object HTMLDivElement]", ...]
```

