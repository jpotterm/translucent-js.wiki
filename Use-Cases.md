## Operators as Functions

It is useful to have operators be functions so that you can use them in higher order functions like `tlc.map` and `tlc.filter`. Translucent keeps a `tlc.op` object that has functional versions of operators.

```javascript
var plus = tlc.op["+"];
plus(1, 2); // 3
```


## Currying

Partial application (currying):

```javascript
var plus1 = plus(1);
plus1(2); // 3
```


## Mapping

Mapping over arrays:

```javascript
var a = [1, 2, 3, 4];
tlc.map(plus1, a); // [2, 3, 4, 5]
```


## Typeclasses

Typeclasses let you use Translucent's features on your own data structures. To map over a tree you could do:

```javascript
function Tree(value, left, right) {
    this.value = value;
    this.left = left;
    this.right = right;
}

function treeMap(f, tree) {
    var left = (tree.left === undefined) ? undefined : treeMap(tree.left);
    var right = (tree.right === undefined) ? undefined : treeMap(tree.right);

    return new Tree(f(tree.value), left, right);
}

// Tell translucent how to map a Tree
tlc.addInstance(Tree, {map: treeMap});

var tree = new Tree(1, new Tree(2), new Tree(3));
tlc.map(plus1, tree); // Tree 2 (Tree 3) (Tree 4)
```


## DOM Elements

Say you have an array of DOM elements, `xs`. If you want to get their offset widths you can do the following.

```javascript
tlc.map(tlc.prop("offsetWidth"), xs); // [132, 493, ...]
```

If you want to sort them from thinnest to widest:

```javascript
tlc.sortBy(tlc.prop("offsetWidth"), xs);
```

If you want to get only elements that have children:

```javascript
tlc.filter(tlc.propCall("hasChildNodes", []), xs);
```


## Event Listeners

Say you have an array of DOM elements, `xs`. If you want to attach an event listener called `clickHandler` to all of them you could do the following.

```javascript
tlc.map(tlc.propCall("addEventListener", ["click", clickHandler]), xs);
```


## Function Composition

Say you have a function that determines if numbers are even:

```javascript
function even(x) {
    return x % 2 === 0;
}
```

Then you can use function composition to easily (and readably) create a function to determine if numbers are odd:

```javascript
var odd = tlc.compose(tlc.not, even);
```