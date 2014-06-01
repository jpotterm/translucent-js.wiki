## Operators

The following operators are functions that can be accessed on the `tlc.op` object. For example: `tlc.op["+"](1, 2)`.

* +
* -
* *
* /
* ===
* <
* <=
* >
* >=
* []

This is useful because JavaScript operators are not first class. For example, this allows you do to:

```javascript
tlc.reduce(tlc.op["+"], 0, [1, 2, 3]); // 6
```

There are also flipped versions of these operators (except the ones that are commutative) in the corresponding `tlc.fop` object. As a rule of thumb, you will generally use `tlc.fop` for partial application. For example:

```javascript
tlc.filter(tlc.fop["<"](3), [1, 2, 3]); // [1, 2]
```


## not(x)

##### Types

`x` :: Boolean  
`return` :: Boolean

##### Description

Returns the logical negation of `x`.