## Methods

### next()
Returns the state described of [iteration protocol](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Iteration_protocols#The_iterator_protocol).

### isLeaf(node)
Returns `true` if node is leaf.
Leaf is all primitive types and objects whose `keys.length === 0`.
```js
var iterator = new RecursiveIterator(root);
var item = iterator.next();

iterator.isLeaf(item.node);
```

### isCircular(object)
Returns `true` if object is circular reference.
```js
var iterator = new RecursiveIterator(root);
var item = iterator.next();

iterator.isCircular(item.node);
```

### destroy()
Clears the cache and queue. It calls automatically at the end of the loop.

### getKeys(object)
Returns keys of object.

### getNode(parent, node, key, path = [], deep = 0)
Returns descriptor of node.

### getChildNodes(node, path, deep)
Returns array of descriptors of nodes.

## Callbacks

### onStepInto(parent, node, key, path, deep)
It calls for each `{Object} node`. If returns `false` object will be skipped:
```js
var root = {
    object: {
        number: 1
    },
    string: 'foo'
};

var iterator = new RecursiveIterator(root);

iterator.onStepInto = function(parent, node, key, path, deep) {
    // prevent step into node
    return false;
};

for(let {node, path} of iterator) {
    console.log(path.join('.'), node);
}

// object    Object {number: 1}
// string    foo
```