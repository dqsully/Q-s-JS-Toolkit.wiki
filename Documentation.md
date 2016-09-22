There are several globals, `qsettings`, `qPromise`, `q`, `qc`, `qelement`, and `qlist`. Each one holds a lot of functionality, and are as shown below. In addition, there are some additions to built-in objects, which I will cover first.

## Additions to built-in types
Hopefully none of these should get in the way of programming normally; they all exist to make code easier to understand or to provide functionality that isn't provided by the browser.

* `Function.prototype.clone()`  
  Returns a 'copy' of the function, with the same properties just applied to an alias function.

* `Object.prototype.getKeys()`  
  Alias for `Object.keys(this)`.

* `Object.prototype.defineProperty(property, descriptor)`  
  Alias for `Object.defineProperty(this, property, descriptor)`
  - `property`: string key of property to define
  - `descriptor`: object with information about property, see [Object.defineProperty() on MDN](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Object/defineProperty)

* `Object.prototype.getOwnPropertyNames`  
  Alias for `Object.getOwnPropertyNames(this)`

* `Object.prototype.getOwnPropertyDescriptor(property)`  
  Alias for `Object.getOwnPropertyDescriptor(this, property)`
  - `property`: string key of property to get descriptor of

* `Object.prototype.hasGetOrSet(property)`  
  Returns a boolean value indicating if the property `this[property]` has been defined with a getter or setter
  - `property`: string key of property to test for a getter or setter

* `Object.prototype.path()`  
  Returns a single object containing keys which are paths to all non-recursive properties, and values of those properties. Basically, if you view nested objects as a tree, this function will flatten that tree. **Note: any objects which reference a previous object in the tree, creating a loop, will be ignored.**

[comment]: # (TODO: Add an example)

* `Object.prototype.equals(compareTo)`  
  Returns a boolean value indicating if two objects (`this` and `compareTo`) are the same, but not necessarily the same instance. This function uses `Object.prototype.path()`, compares the object structures, and then values. **Note: any objects which reference a previous object in the tree, creating a loop, will be ignored.**
  - `compareTo`: another object of which to compare `this` to

* `Object.prototype.extend(toAppend)`  
  Copies all keys and values of `toAppend` to `this`, or which will define getters and/or setters.
  - `toAppend`: an object whose keys and values will be copied to `this`; if an object in `toAppend` has only the keys `'get'` or `'set'`, then this function will define the property with the same key with the specified getter and/or setter

* `Object.prototype.keyOf(value)`  
  Basically the `Object` version of `indexOf`. However, I would not count on this function being as fast as the native implementation for Arrays.
  - `value`: the value to search for

* `Object.prototype.if(condition, func)`  
  An inline, contextualized if statement.
  - `condition`: a boolean, indicating whether or not to run `func`
  - `func`: a function, called with `this` as the one and only parameter (`func(this)`)

* `Object.prototype.for(start, end, func)`  
  An inline, contextualized for statement.
  - `start`: the starting index/number
  - `end`: the ending index/number, never reached
  - `func`: a function, called with the index/number as its first parameter, and `this as the second (`func(i, this)`)

* `Object.prototype.foreach(func)`  
  An inline, contextualized foreach statement using the keys from `this.getKeys()`.
  - `func`: a function, called with the current property of this object as its first parameter, `this` as its second, and the key for the current property as the third (`func(this[keys[i]], this, keys[i])`)

* `String.prototype.containsAny(find, [begin])`  
  Returns a boolean value indicating if this string has any of the characters or strings in `find`, starting at `begin`
  - `find`: a string containing characters to search for or an array containing characters/strings to search for
  - `begin`: the index to start searching at

* `String.prototype.containsOnly(find, [begin])`  
  Returns a boolean value indicating if this string has *only* characters in `find`, starting at `begin`
  - `find`: a string containing characters to search for or an array containing characters to search for

* `KeyboardEvent.prototype.getKey([force])`  
  Polyfill for `KeyboardEvent.prototype.key`.
  - `force`: a boolean value indicating if the polyfill implementation should be used anyways, even if the browser supports `KeyboardEvent.prototype.key`

* `Number.prototype.bound(lower, higher)`  
  An easy way to limit a number between two bounds, instead of using `Math.min(higher, Math.max(lower, n))` (basically an alias for that). Note however, that `higher` does not have to be greater than `lower`; this function is smart enough to switch the two around.
  - `lower`: usually the lower bound
  - `higher`: usually the higher bound

## The `q` global
The `q` object is the most common way to access anything in the toolkit. It includes functions like limiting calls to a maximum frequency, getting the width of the scrollbar, and built-in javascript bezier animation callbacks.

* `q(selector, [options])`  
  Returns instances of `qelement`s for every element that matches the given CSS selector. Uses `querySelectorAll` from the browser for searching.
  - `selector`: a CSS selector to grab elements
  - `options`: an object containing any of the following properties
    - `searchIn`: an `HTMLElement` or `qelement` for which to search in
    - `forceList`: a boolean value indicating if the value should always be a list (if set to false, `null`, a `qelement`, or a `qlist` of `qelement`s may be returned)

* `q(element)`  
  Converts `element` into a `qelement` or all the elements in `element` into `qelements`
  - `element`: element to transform into a `qelement`, or an array or `qlist` of elements to transform into `qelement`s

* `q.record(key)`  
  Alias for `window.localStorage.getItem(key)`.
  - `key`: the string key to grab saved data

* `q.record(key, value)`  
  Alias for `window.localStorage.setItem(key, value || '')`.
  - `key`: the string key to save data to
  - `value`: the data to save

* `q.setup(options)`  
  A quick method to set properties in `qsettings`.
  - `options`: an object who's keys and values will be copied to `qsettings`

* `q.async(...)`  
  An alias for `window.setTimeout(...)`

* `q.timer(...)`  
  An alias for `window.setInterval(...)`

* `q.log([out], [...])`  
  Basically an alias for `console.log`, but which also prints out the line number and returns the first argument.
  - `out`: the value to print out to the log and return
  - `...`: more values to print out

* `q.ref()`  
  Returns a different string every time, used for unique ids

* `q.limit(modifier, timeout, func)`  
  Returns an event handler function, to be registered to an event, which uses the input functions to limit the frequency that `func` is called.
  - `modifier`: a function which has access to the current and previous arguments, and returns a potentially modified version, which will become the current arguments (`function(newargs, oldargs)`)
  - `timeout`: a function which sets a timeout on the callback supplied as the first and only argument; the timeout could be `setTimeout`, `requestAnimationFrame`, or any other callback function (`function(callback)`)
  - `func`: the function that will be called at a rate determined by `timeout` and with arguments modified by `modifier`. 