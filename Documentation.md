There are several globals, `qsettings`, `qPromise`, `qevent`, `q`, `qc`, `qelement`, `qlist`, and `qnet`. Each one holds a lot of functionality, and are as shown below. In addition, there are some additions to built-in objects, which I will cover first.

## Additions to built-in types
Hopefully none of these should get in the way of programming normally; they all exist to make code easier to understand or to provide functionality that isn't provided by the browser.

* `Function.prototype.clone()`  
  Returns a 'copy' of the function, with the same properties just applied to an alias function.
  - returns a function: alias/copy of `this`

* `Object.prototype.getKeys()`  
  Alias for `Object.keys(this)`.
  - returns an array: list of keys

* `Object.prototype.defineProperty(property, descriptor)`  
  Alias for `Object.defineProperty(this, property, descriptor)`
  - `property`: string key of property to define
  - `descriptor`: object with information about property, see [Object.defineProperty() on MDN](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Object/defineProperty)
  - returns `this`

* `Object.prototype.getOwnPropertyNames`  
  Alias for `Object.getOwnPropertyNames(this)`
  - returns an array: own property names

* `Object.prototype.getOwnPropertyDescriptor(property)`  
  Alias for `Object.getOwnPropertyDescriptor(this, property)`
  - `property`: string key of property to get descriptor of
  - returns an object: property descriptor

* `Object.prototype.hasGetOrSet(property)`  
  Returns a boolean value indicating if the property `this[property]` has been defined with a getter or setter
  - `property`: string key of property to test for a getter or setter
  - returns a boolean

* `Object.prototype.path()`  
  Returns a single object containing keys which are paths to all non-recursive properties, and values of those properties. Basically, if you view nested objects as a tree, this function will flatten that tree. **Note: any objects which reference a previous object in the tree, creating a loop, will be ignored.**
  - returns an object: follows this schema:
    - `key1[.key2][.key3][...]`: `this.key[.key2][.key3][...]`

[comment]: # (TODO: Add an example)

* `Object.prototype.equals(compareTo)`  
  Returns a boolean value indicating if two objects (`this` and `compareTo`) are the same, but not necessarily the same instance. This function uses `Object.prototype.path()`, compares the object structures, and then values. **Note: any objects which reference a previous object in the tree, creating a loop, will be ignored.**
  - `compareTo`: another object of which to compare `this` to
  - returns a boolean

* `Object.prototype.extend(toAppend)`  
  Copies all keys and values of `toAppend` to `this`, or which will define getters and/or setters.
  - `toAppend`: an object whose keys and values will be copied to `this`; if an object in `toAppend` has only the keys `'get'` or `'set'`, then this function will define the property with the same key with the specified getter and/or setter

* `Object.prototype.keyOf(value)`  
  Basically the `Object` version of `indexOf`. However, I would not count on this function being as fast as the native implementation for Arrays.
  - `value`: the value to search for
  - returns a value: a key

* `Object.prototype.if(condition, func)`  
  An inline, contextualized if statement.
  - `condition`: a boolean, indicating whether or not to run `func`
  - `func`: a function, called with `this` as the one and only parameter (`func(this)`)
  - returns `this`

* `Object.prototype.for(start, end, func)`  
  An inline, contextualized for statement.
  - `start`: the starting index/number
  - `end`: the ending index/number, never reached
  - `func`: a function, called with the index/number as its first parameter, and `this as the second (`func(i, this)`)
  - returns `this`

* `Object.prototype.foreach(func)`  
  An inline, contextualized foreach statement using the keys from `this.getKeys()`.
  - `func`: a function, called with the current property of this object as its first parameter, `this` as its second, and the key for the current property as the third (`func(this[keys[i]], this, keys[i])`)
  - returns `this`

* `String.prototype.containsAny(find, [begin])`  
  Returns a boolean value indicating if this string has any of the characters or strings in `find`, starting at `begin`
  - `find`: a string containing characters to search for or an array containing characters/strings to search for
  - `[begin]`: the optional index to start searching at
  - returns a boolean

* `String.prototype.containsOnly(find, [begin])`  
  Returns a boolean value indicating if this string has *only* characters in `find`, starting at `begin`
  - `find`: a string containing characters to search for or an array containing characters to search for
  - `[begin]`: the optional index to start searching in
  - returns a boolean

* `KeyboardEvent.prototype.getKey([force])`  
  Polyfill for `KeyboardEvent.prototype.key`.
  - `[force]`: an optional boolean value indicating if the polyfill implementation should be used anyways, even if the browser supports `KeyboardEvent.prototype.key`
  - returns a string: the key from a `KeyboardEvent`

* `Number.prototype.bound(lower, higher)`  
  An easy way to limit a number between two bounds, instead of using `Math.min(higher, Math.max(lower, n))` (basically an alias for that). Note however, that `higher` does not have to be greater than `lower`; this function is smart enough to switch the two around.
  - `lower`: usually the lower bound
  - `higher`: usually the higher bound
  - returns a number: bounded by the two inputs

## The `q` global
The `q` object is the most common way to access anything in the toolkit. It includes functions like limiting calls to a maximum frequency, getting the width of the scrollbar, and built-in javascript bezier animation callbacks.

* `q(selector, [options])`  
  Returns instances of `qelement`s for every element that matches the given CSS selector. Uses `querySelectorAll` from the browser for searching.
  - `selector`: a CSS selector to grab elements
  - `[options]`: an optional object with any of the following properties
    - `[searchIn]`: an optional `HTMLElement` or `qelement` for which to search in
    - `[forceList]`: an optional boolean value indicating if the value should always be a list (if set to false, `null`, a `qelement`, or a `qlist` of `qelement`s may be returned)
  - returns any of the following:
    - a `qlist` of `qelements`: if `options.forceList` or if there are multiple elements selected
    - a `qelement`: if there is only one element selected
    - `null`: if no elements are selected

* `q(element)`  
  Converts `element` into a `qelement` or all the elements in `element` into `qelements`
  - `element`: element to transform into a `qelement`, or an array or `qlist` of elements to transform into `qelement`s
  - returns a `qelement` or `qlist` of `qelement`s

* `q.record(key)`  
  Alias for `window.localStorage.getItem(key)`.
  - `key`: the string key to grab saved data
  - returns a string: value from localStorage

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
  - `[out]`: the value to print out to the log and return
  - `[...]`: more values to print out
  - returns `out`

* `q.ref()`  
  Returns a different string every time, used for unique ids
  - returns a string: 'unique' id

* `q.limit(modifier, timeout, func)`  
  Returns an event handler function, to be registered to an event, which uses the input functions to limit the frequency that `func` is called.
  - `modifier`: a function which has access to the current and previous arguments, and returns a potentially modified version, which will become the current arguments (`function(newargs, oldargs)`)
  - `timeout`: a function which sets a timeout on the callback supplied as the first and only argument; the timeout could be `setTimeout`, `requestAnimationFrame`, or any other callback function (`function(callback)`)
  - `func`: the function that will be called at a rate determined by `timeout` and with arguments modified by `modifier`.
  - returns a function: intended to be registered as an event handler

* `q.lineNumber([stackBack])`  
  Returns parsed information about the call stack, from `stackBack` frames back. If `stackBack` is 0, the referenced stack frame is the function that called `q.lineNumber`.
  - `[stackBack]`: the number of stack frames back from the current frame to get information from
  - returns an object:
    - `.isNative`: boolean value indicating if the frame contains native code
    - `.func`: the name of the function in the stack frame
    - `.hasName`: boolean value indicating if the function has a name or is anonymous
    - `.script`: the name and path of the script containing the function
    - `.line`: the line of the function in the script
    - `.col`: the column of the function in the script
    - `.raw`: the raw, unparsed string containing information about the stack frame
    - `.file`: just the name of the script containing the function

* `q.loaded`  
  A boolean value indicating if the page has loaded

* `q.onready`
  A `qevent` that is called only once when the DOM is loaded, or on page load as a fallback

* `q.onload`
  A `qevent` that is called only once when the page is loaded

* `q.registerEventHandlers([searchIn])`  
  Registers all values of elements with the `qclick` property to the `onclick` event handler, with the value being the name of a global function
  - `[searchIn]`: the optional element to search inside

* `q.is(...)`  
  Returns a value indicating if all arguments are defined (aka not `undefined`)
  - `...`: a value to test if defined
  - returns a boolean: are all arguments not `undefined`?

* `q.demoAnimation(animations, name)`  
  Runs an animation repeatedly specified by `animations`, saving the state with the key `name`, so that the animation only happens once per browser.
  - `animations`: an array of objects, with the last object indicating the final state once animation is over (how to return back to normal)
    - `#`: an object, indexed in the array
      - `properties`: an array of objects, specifying which styles to apply to which elements
        - `#`: an object, with the following properties
          - `em`: a `qelement` to apply styles to
          - `styles`: a string of CSS rules, of which to apply to `em`
      - `time`: the time to wait until moving to the next index in `animations`; not necessary for the last index
  - `name`: an id to save the animation state to, so that when canceled, it never runs again
  - returns a function: when called implements the final state in `animations`, and if `name` is set, saves to prevent any other animation with the same `name` from happening again.

* `q.generateCSSFunction(options)`  
  Generates a CSS shortcut function and adds it to the `q` global.
  - `options`: an object
    - `name`: a string, indicating the CSS function name and the name to register the function under `q`
    - `versions`: an array, containing the different 'overloaded' versions of the CSS function
      - `#`: an object, containing information about a version of the CSS function
        - `[testfor]`: an optional object, containing conditions to choose a version; currently only `numArguments` is implemented
          - `numArguments`: an optional number, indicating how many arguments the CSS function version accepts
        - `argumentTypes`: an array, containing information about which arguments are of which types
          - `#`: a number (enum), indicating a argument type, the types are as follows:
            - 0: `<number>`
            - 1: `<angle>`
            - 2: `<length>`
            - 3: `<percentage>`
            - 4: `<length-percentage>`

* `q.CSSTimingFunctions`  
  An object containing the parameters for common cubic-bezier easing functions; mirrors that of the CSS spec.

* `q.bezierAnimation(callback, duration, [options])`  
  Repeatedly calls `callback` with a value always starting at 0 and ending at 1. This implementation uses an optimized version of the Cubic Bezier curve and using binary search. The number of times that the binary search system runs is defined by `qsettings.bezierAccuracy`, so the actual accuracy is defined by 1/(2^n).
  - `callback`: the function to call per interval with the first parameter being the y-value (usually between 0 and 1)
  - `duration`: the number of milliseconds to run the animation for
  - `[options]`: an optional object, contains information about how to run the animation
    - `[x1]`, `[y1]`, `[x2]`, `[y2]`: numbers which are the inputs for the `cubic-bezier` CSS function
    - `[timingFunction]`: the name of the timing function to use, if the above parameters haven't been set (defaults to `ease`)
    - `[interval]`: a number indicating the interval in milliseconds to call the animation, or another value indicating to animate on every frame
    - `[onend]`: a function to call when the animation is over

* `q.isCSSValueSupported(property, value)`  
  Returns a boolean indicating if the value for the CSS property is supported in the current configuration.
  - `property`: a CSS property to test in
  - `value`: a CSS value for `property` to test support for
  - returns a boolean: is `property: value;` supported in CSS?

