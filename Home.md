#Usage
Re-mutable may be used in one of two ways: 

**1) Single operation helper functions:**

To use re-mutable this way, simply require and call any of the exported functions described below.

```javascript
    //typical reducer:
    var update = require("re-mutable");
    
    module.exports = function (state, action) {
        switch (action.type) {
            case Actions.Types.ACTION_1:
                return update.set(state, ["some", "path"], action.value);
            case Actions.Types.ACTION_2:
                return update.unset(state, ["some", "path"]);
        }
    };
```

***

**2) Multi operation chained statements:**

To use re-muatble this way, require the module as usual but instead of passing the initial state to each function call,
pass it to the object itself and chain operation together:

```javascript
    //typical reducer:
    var update = require("re-mutable");
    
    module.exports = function (state, action) {
        switch (action.type) {
            case Actions.Types.ACTION_1:
                return update(state).set(["some", "path"], action.value).end();
            case Actions.Types.ACTION_2:
                return update(state).unset(["some", "path"]).end();
        }
    };
```

***
## Functions

<dl>
<dt><a href="#unset">unset(state, path)</a> ⇒ <code>object</code></dt>
<dd></dd>
<dt><a href="#set">set(state, path, val)</a> ⇒ <code>object</code></dt>
<dd></dd>
<dt><a href="#decrement">decrement(state, path, [by])</a> ⇒ <code>object</code></dt>
<dd></dd>
<dt><a href="#increment">increment(state, path, [by])</a> ⇒ <code>object</code></dt>
<dd></dd>
<dt><a href="#concat">concat(state, path, items)</a> ⇒ <code>object</code></dt>
<dd></dd>
<dt><a href="#prepend">prepend(state, path, items)</a> ⇒ <code>object</code></dt>
<dd></dd>
<dt><a href="#prepend">prepend(state, path, items)</a> ⇒ <code>object</code></dt>
<dd></dd>
<dt><a href="#splice">splice(state, path, index, howMany, [...items])</a> ⇒ <code>object</code></dt>
<dd></dd>
<dt><a href="#push">push(state, path, item)</a> ⇒ <code>object</code></dt>
<dd></dd>
</dl>

## Typedefs

<dl>
<dt><a href="#path">path</a> : <code>string</code> | <code>Array.&lt;string&gt;</code></dt>
<dd></dd>
</dl>

<a name="unset"></a>

## unset(state, path) ⇒ <code>object</code>
**Returns**: <code>object</code> - either the next state or the remutable object, depending on usage  

| Param | Type | Description |
| --- | --- | --- |
| state | <code>object</code> | The starting state |
| path | <code>[path](#path)</code> | The path may be an array or keys or a dot delimited string |

**Example**  
```js
var update = require("re-mutable");
var state = { a: [1, 2, 3], b: 1 };

console.log(update.unset(state, ["b"]));
//=> { a: [1, 2, 3] }

console.log(update.unset(state, ["a", 1]));
//=> { a: [1, 3] }
```
<a name="set"></a>

## set(state, path, val) ⇒ <code>object</code>
**Returns**: <code>object</code> - either the next state or the remutable object, depending on usage  

| Param | Type | Description |
| --- | --- | --- |
| state | <code>object</code> | The starting state |
| path | <code>[path](#path)</code> | The path may be an array or keys or a dot delimited string |
| val | <code>\*</code> | The value to set at the specified path |

**Example**  
```js
var update = require("re-mutable");
var state = { a: [1, 2, 3] };

console.log(update.set(state, ["b", "c"], 1));
//=> { a: [1, 2, 3], b: { c: 1 } }
```
<a name="decrement"></a>

## decrement(state, path, [by]) ⇒ <code>object</code>
**Returns**: <code>object</code> - either the next state or the remutable object, depending on usage  

| Param | Type | Default | Description |
| --- | --- | --- | --- |
| state | <code>object</code> |  | The starting state |
| path | <code>[path](#path)</code> |  | The path may be an array or keys or a dot delimited string |
| [by] | <code>number</code> | <code>1</code> | The amount to decrement by |

**Example**  
```js
var update = require("re-mutable");
var state = { a: [1, 2, 3] };

console.log(update.decrement(state, ["a", 0], 3));
//=> { a: [-2, 2, 3] }
```
<a name="increment"></a>

## increment(state, path, [by]) ⇒ <code>object</code>
**Returns**: <code>object</code> - either the next state or the remutable object, depending on usage  

| Param | Type | Default | Description |
| --- | --- | --- | --- |
| state | <code>object</code> |  | The starting state |
| path | <code>[path](#path)</code> |  | The path may be an array or keys or a dot delimited string |
| [by] | <code>number</code> | <code>1</code> | The amount to increment by |

**Example**  
```js
var update = require("re-mutable");
var state = { a: [1, 2, 3] };

console.log(update.increment(state, ["a", 0], 3));
//=> { a: [4, 2, 3] }
```
<a name="concat"></a>

## concat(state, path, items) ⇒ <code>object</code>
**Returns**: <code>object</code> - either the next state or the remutable object, depending on usage  

| Param | Type | Description |
| --- | --- | --- |
| state | <code>object</code> | The starting state |
| path | <code>[path](#path)</code> | The path may be an array or keys or a dot delimited string |
| items | <code>\*</code> | The items to concat onto the array at the given path |

**Example**  
```js
var update = require("re-mutable");
var state = { a: [1, 2, 3] };

console.log(update.concat(state, ["a"], [4, 5]));
//=> { a: [1, 2, 3, 4, 5] }
```
<a name="prepend"></a>

## prepend(state, path, items) ⇒ <code>object</code>
**Returns**: <code>object</code> - either the next state or the remutable object, depending on usage  

| Param | Type | Description |
| --- | --- | --- |
| state | <code>object</code> | The starting state |
| path | <code>[path](#path)</code> | The path may be an array or keys or a dot delimited string |
| items | <code>\*</code> | The items to prepend onto the array at the given path |

**Example**  
```js
var update = require("re-mutable");
var state = { a: [1, 2, 3] };

console.log(update.prepend(state, ["a"], [4, 5]));
//=> { a: [4, 5, 1, 2, 3] }
```
<a name="prepend"></a>

## prepend(state, path, items) ⇒ <code>object</code>
**Returns**: <code>object</code> - either the next state or the remutable object, depending on usage  

| Param | Type | Description |
| --- | --- | --- |
| state | <code>object</code> | The starting state |
| path | <code>[path](#path)</code> | The path may be an array or keys or a dot delimited string |
| items | <code>\*</code> | The items to prepend onto the array at the given path |

**Example**  
```js
var update = require("re-mutable");
var state = { a: [1, 2, 3] };

console.log(update.prepend(state, ["a"], [4, 5]));
//=> { a: [4, 5, 1, 2, 3] }
```
<a name="splice"></a>

## splice(state, path, index, howMany, [...items]) ⇒ <code>object</code>
**Returns**: <code>object</code> - either the next state or the remutable object, depending on usage  

| Param | Type | Description |
| --- | --- | --- |
| state | <code>object</code> | The starting state |
| path | <code>[path](#path)</code> | The path may be an array or keys or a dot delimited string |
| index | <code>number</code> | An integer that specifies at what position to add/remove items, Use negative values to specify the position from the end of the array |
| howMany | <code>number</code> | The number of items to be removed. If set to 0, no items will be removed |
| [...items] | <code>\*</code> | items to splice in |

**Example**  
```js
var update = require("re-mutable");
var state = { a: [1, 2, 3] };

console.log(update.splice(state, ["a"], 0, 0, 0));
//=> { a: [0, 1, 2, 3] }
```
<a name="push"></a>

## push(state, path, item) ⇒ <code>object</code>
**Returns**: <code>object</code> - either the next state or the remutable object, depending on usage  

| Param | Type | Description |
| --- | --- | --- |
| state | <code>object</code> | The starting state |
| path | <code>[path](#path)</code> | The path may be an array or keys or a dot delimited string |
| item | <code>\*</code> | The item to push onto the array |

**Example**  
```js
var update = require("re-mutable");
var state = { a: [1, 2, 3] };

console.log(update.push(state, ["a"], 4));
//=> { a: [1, 2, 3, 4] }
```
<a name="path"></a>

## path : <code>string</code> &#124; <code>Array.&lt;string&gt;</code>
**Example**  
```js
var state = { path: { to: { num: 1} } };
var strPath = "path.to.num"
var arrPath = ["path", "to", "num"]