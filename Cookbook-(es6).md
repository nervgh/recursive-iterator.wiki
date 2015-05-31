## Iterator (not recursive)
Simple iterator based on `{RecursiveIterator}` instead `forEach` method.

**Description**
```js
import RecursiveIterator from 'your_path';

class Iterator extends RecursiveIterator {
    /**
     * @param {Object|Array} iterated
     */
    constructor(iterated) {
        super(iterated, 1, false, 1);
    }
}

export default Iterator;
```
**Usage**
```js
import Iterator from 'your_path';

for(let {node, key} of new Iterator([1, 2, 3])) {
    console.log(node);
}

for(let {node, key} of new Iterator(document.getElementsByTagName('h1'))) {
    console.log(node, key);
}
```

## DomIterator
Example of DOM iterator.

**Description**
```js
import RecursiveIterator from 'your_path';

class DomIterator extends RecursiveIterator {
    /**
     * @param {*} arguments_
     */
    constructor(...arguments_) {
        super(...arguments_);
    }
    /**
     * @param {*} any
     * @returns {Boolean}
     */
    isLeaf(any) {
        if (!isObject(any)) return true;
        return !any.children.length;
    }
    /**
     * Returns descriptors of child nodes
     * @param {Object} node
     * @param {Array} path
     * @param {Number} deep
     * @returns {Array<Object>}
     */
    getChildNodes(node, path, deep) {
        return Array.from(node.children).map((value) =>
            this.getNode(node, value, value.tagName, path.concat(value.tagName), deep + 1)
        );
    }
}

/**
 * @param {*} any
 * @returns {Boolean}
 */
function isObject(any) {
    return any !== null && typeof any === 'object';
}

export default DomIterator;
```
**Usage**
```html
<ul id="root">
    <li>1
        <ul>
            <li>1.1</li>
            <li>1.2</li>
        </ul>
    </li>
    <li>2</li>
</ul>
```
```js
import DomIterator from 'your_path';

var root = document.getElementById('root');

for(let {node, path} of new DomIterator(root)) {
    console.log(path.join('.'), node);
}

// LI    <li>​…​</li>​
// LI.UL    <ul>​…​</ul>​
// LI.UL.LI    <li>​1.1​</li>​
// LI.UL.LI    <li>​1.2​</li>​
// LI    <li>​2​</li>​
```

## Deep copy / Deep clone

```js
var toString = Object.prototype.toString;

/**
 * @param {*} any
 * @returns {Boolean}
 */
function isObject(any) {
    return any !== null && typeof any === 'object';
}

/**
 * @param {*} any
 * @returns {String}
 */
function getType(any) {
    return toString.call(any).slice(8, -1);
}

/**
 * @param {*} any
 * @returns {*}
 */
function shallowCopy(any) {
    var type = getType(any);
    switch (type) {
        case 'Object':
            return {};
        case 'Array':
            return [];
        case 'Date':
            return new Date(any);
        case 'RegExp':
            return new RegExp(any);
        case 'Number':
        case 'String':
        case 'Boolean':
        case 'Undefined':
        case 'Null':
            return any;
        default:
            return String(any);
    }
}

/**
 * @param {*} any
 * @param {Boolean} [deep]
 * @returns {*}
 */
function copy(any, deep = false) {
    if (!deep || !isObject(any)) {
        return shallowCopy(any);
    }

    var map = new Map();
    var rootNode = shallowCopy(any);
    map.set(any, rootNode);

    for(var {parent, node, key} of new RecursiveIterator(any, 1, true)) {
        var parentNode = map.get(parent);
        var cloneNode = shallowCopy(node);
        parentNode[key] = cloneNode;
        map.set(node, cloneNode);
    }

    map.clear();

    return rootNode;
}

// ---------------------------------
// USAGE
// ---------------------------------

var some = {
    foo: {
        bar: 1
    }
};

var clone = copy(some, true);
alert(JSON.stringify(clone));
alert(clone === some); // false
```