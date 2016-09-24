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

## The `qelement` type (and global)
A `qelement` is a wrapper for the built-in `HTMLElement` or `Node` types, which also allows for chaining. Most functions, with the right parameters, will return the same `qelement`, allowing you to call as many functions on the same `qelement` as you want, all in one line (not recommended, add some whitespace for organization).

* `new qelement(element)`  
  Converts `element` into a `qelement`.
  - `element`: a string defining the type of a new element, or a Node/HTMLElement to wrap
  - Returns a `qelement`: wrapping the one defined in `element`

* `qelement.fromNodes(nodelist)`  
  Converts `nodelist` or all nodes in `nodelist` into a `qelement` or `qlist` of `qelements`, respectively.
  - `nodelist`: the node or array of nodes (or `HTMLCollection` or `NodeList`) to convert
  - Returns a `qelement` or `qlist` of `qelement`s

* `qelement.is(test)`  
  Returns if `test` is a `Node` or `qelement`.
  - `test`: thing to test
  - Returns a boolean: is `test` a `Node` or `qelement`?

* `qelement.isem(test)`  
  Returns if `test` is a `HTMLElement` or `qelement`.
  - `test`: thing to test
  - Returns a boolean: is `test` a `HTMLElement` or `qelement`?

* `qelement.isstr(test)`
  Returns if `test` is a `Node` or `qelement` or a string.
  - `test`: thing to test
  - Returns a boolean: is `test` a `Node` or `qelement` or a string?

* `qelement.isemstr(test)`
  Returns if `test` is a `HTMLElement` or `qelement` or a string.
  - `test`: thing to test
  - Returns a boolean: is `test` a `Node` or `qelement` or a string?

* `qelement.onextensions`  
  An object containing custom user-defined events. Each entry's key is the name of the event (like `click`) and each entry's value is a function, with two parameters: `me` (the `qelement`) and `ev` (the registered `qevent` to trigger). Each function can call `ev.t(...)` to trigger the event handlers, and should return another function which can be called to destroy the event.

* `qelement.prototoype.on(name)`  
  Gets the `qevent` or `qevents` specified by `name`
  - `name`: a string or array of strings, specifying the `qevents` to get.
  - Returns a `qevent` or array of `qevent`s: the requested events

* `qelement.prototype.on(name, func, [callNow])`  
  Registers the handler `func` with the event `name`.
  - `name`: a string or array of strings specifying the events to register handlers to
  - `func`: the function to register as an event handler
  - `[callNow]`: a boolean specifying if the handler should also be called immediately
  - Returns `this`

* `qelement.prototype.non(name)`  
  Destroys the event `name`.
  - `name`: the string specifying the event to destroy
  - Returns `this`

* `qelement.prototype.id()`  
  Gets the element id.
  - Returns a string: the id of the wrapped element

* `qelement.prototype.id(newid)`  
  Sets the element's id.
  - `newid`: the new id for the wrapped element
  - Returns `this`

* `qelement.prototype.class([add], [rem])`  
  Adds and/or removes class(es) from the wrapped element.
  - `[add]`: a string or array of strings to add to the wrapped element's class
  - `[rem]`: a string or array of strings to remove from the wrapped element's class

* `qelement.prototype.classes()`  
  Gets the element's class list.
  - Returns DOMTokenList: the class list of the wrapped element

* `qelement.prototype.classes(...)`  
  Sets the element's className, after stringing together all of the arguments.
  - `...`: a bunch of strings to concatenate with `' '` in-between, and to set the className with
  - Returns `this`

* `qelement.prototype.hasClass(searchFor)`  
  Gets if the wrapped element's class list contains the specified string/class.
  - `searchFor`: the class to search for
  - Returns a boolean: is `searchFor` contained in the class list?

* `qelement.prototype.addClass(...)`  
  Adds all of the specified classes to the wrapped element.
  - `...`: a bunch of strings to add to the wrapped element's class list
  - Returns `this`

* `qelement.prototype.remClass(...)`  
  Remove all of the specified classes from the wrapped element.
  - `...`: a bunch of strings to remove from the wrapped element's class list
  - Returns `this`

* `qelement.prototype.togClass(c)`  
  Toggle the class `c`, and return if it was enabled
  - `c`: a string, the name of the class to toggle
  - Returns a boolean: was the class enabled or disabled?

* `qelement.prototype.text()`  
  Returns the value of an Input element or Select element, or the text content of the wrapped element.
  - Returns a string: the value or text content of the wrapped element

* `qelement.prototype.text(t)`  
  Sets the value of an Input or Select element, or the text content of the wrapped element.
  - `t`: the text value to set
  - Returns `this`

* `qelement.prototype.title()`  
  Gets the title of the wrapped element.
  - Returns a string: title of the wrapped element

* `qelement.prototype.title(t)`  
  Sets the title of the wrapped element.
  - `t`: the new title of the element
  - Returns `this`

* `qelement.prototype.html()`  
  Gets the inner html of the wrapped element.
  - Returns a string: the inner html of the wrapped element

* `qelement.prototype.html(h)`  
  Sets the inner html of the wrapped element.
  - `h`: the new inner html
  - Returns `this`

* `qelement.prototype.appendHtml(h)`  
  Appends `h` to the inner html of the wrapped element.
  - `h`: the html to append
  - Returns `this`

* `qelement.prototype.outerHtml()`  
  Gets the outer html of the wrapped element.
  - Returns a string: outer html of the wrapped element

* `qelement.prototype.outerHtml(h)`  
  Sets the outer html of the wrapped element.
  - `h`: the new outer html of the wrapped element
  - Returns `this`

* `qelement.prototype.children()`  
  Gets a `qlist` of all of the children nodes of the wrapped element.
  - Returns a `qlist` of `qelement`s: all of the children nodes

* `qelement.prototype.children(index)`  
  Gets the child at `index`, or the children specified by the indices in `index`.
  - `index`: a number or array of numbers, positive or negative (negative indexes from the end of the array), to grab children from
  - Returns a `qelement` or array of `qelements`: the selected `qelement`(s)

* `qelement.prototype.childCount`  
  A getter for the number of children the wrapped element contains.

* `qelement.prototype.index`  
  A getter for the index of the wrapped element in the parent's child elements.

* `qelement.prototype.nodeIndex`  
  A getter for the index of the wrapped element in the parent's child nodes.

* `qelement.prototype.append(child)`  
  Appends the child element to the wrapped element.
  - `child`: a string for a new element (returned), or an element or `qelement` to append
  - Returns a `qelement` or `this`: if the function made a new element from a string, it is returned.

* `qelement.prototype.insertAt(child, index)`  
  Inserts the child element into the wrapped element at index `index`.
  - `child`: a string for a new element (returned), or an element or `qelement` to insert
  - `index`: a number indicating where to insert the specified element
  - Returns a `qelement` or `this`: if the function made a new element from a string, it is returned.

* `qelement.prototype.insertBefore(child, before)`  
  Inserts the child element into the wrapped element before `before`.
  - `child`: a string for a new element (returned), or an element or `qelement` to insert
  - `before`: an element or qelement to insert `child` before
  - Returns a `qelement` or `this`: if the function made a new element from a string, it is returned.

* `qelement.prototype.detach()`  
  Removes the wrapped element from it's parent
  - Returns `this`

* `qelement.prototype.appendTo(parent)`  
  Appends the wrapped element to the specified element.
  - `parent`: a string for a new element (returned), or an element or `qelement` to append to
  - Returns a `qelement` or `this`: if the function made a new element from a string, it is returned.

* `qelement.prototype.insertInto(parent, index)`  
  Inserts the wrapped element into the specified element at index `index`.
  - `parent`: a string for a new element (returned), or an element or `qelement` to insert into
  - `index`: a number indicating where to insert the specified element
  - Returns a `qelement` or `this`: if the function made a new element from a string, it is returned.

* `qelement.prototype.insertBeforeIn(parent, before)`
  Inserts the wrapped element into the specified parent element before `before`.
  - `parent`: an element or `qelement` to insert into
  - `before`: an element or `qelement` to insert before
  - Returns `this`

* `qelement.prototype.insertBeforeThis(element)`  
  Inserts the specified element before the wrapped element.
  - `element`: a string for a new element (returned), or an element or `qelement` to insert
  - Returns a `qelement` or `this`: if the function made a new element from a string, it is returned.

* `qelement.prototype.insertAfterThis(element)`  
  Inserts the specified element after the wrapped element.
  - `element`: a string for a new element (returned), or an element or `qelement` to insert
  - Returns a `qelement` or `this`: if the function made a new element from a string, it is returned.

* `qelement.prototype.previousSibling`  
  A getter for the previous sibling (in a `qelement`)

* `qelement.prototype.nextSibling`  
  A getter for the next sibling (in a `qelement`)

* `qelement.prototype.remove(child)`  
  Removes `child` or all elements in `child` or the element at `child` from the wrapped element
  - `child`: the element, array of elements, or index of an element to remove
  - Returns `this`

* `qelement.prototype.hasSelection`  
  **Only works on `HTMLInputElement`s**. A getter that returns if the element has a selection.

* `qelement.prototype.cursor()`  
  **Only works on `HTMLInputElement`s**. Returns the position of the cursor (or start of selection)
  - Returns a number: the position of the cursor or start of the selection

* `qelement.prototype.cursor(index)`  
  **Only works on `HTMLInputElement`s**. Sets the position of the cursor
  - `index`: the index to set the cursor to
  - Returns `this`

* `qelement.prototype.selection()`  
  **Only works on `HTMLInputElement`s**. Returns the beginning and end of the selection
  - Returns an array: `[selectionStart, selctionEnd]`

* `qelement.prototype.selection(begin)`  
  **Only works on `HTMLInputElement`s**. Moves the cursor to `begin`
  - `begin`: the index to move the cursor to
  - Returns `this`

* `qelement.prototype.selection(begin, end)`  
  **Only works on `HTMLInputElement`s**. Changes the selection to start from `begin` and end at `end`.
  - `begin`: the starting index of the new selection
  - `end`: the ending index of the new selection
  - Returns `this`

* `qelement.prototype.firstChild`  
  A getter for the wrapped element's first element child.

* `qelement.prototype.firstNodeChild`  
  A getter for the wrapped element's first node child.

* `qelement.prototype.lastChild`  
  A getter for the wrapped element's last element child.

* `qelement.prototype.lastChild`  
  A getter for the wrapped element's last node child.

* `qelement.prototype.parent`  
  A getter for the wrapped element's parent element.

* `qelement.prototype.parentNode`  
  A getter for the wrapped element's parent node.

* `qelement.prototype.height`  
  A getter for the wrapped element's height.

* `qelement.prototype.width`  
  A getter for the wrapped element's width.

* `qelement.prototype.clientHeight`  
  A getter for the wrapped element's client height.

* `qelement.prototype.clientWidth`  
  A getter for the wrapped element's client width.

* `qelement.prototype.outerHeight`  
  A getter which calculates the total height (including margin).

* `qelement.prototype.outerWidth`  
  A getter which calculates the total width (including margin).

* `qelement.prototype.style()`  
  Returns the wrapped element's style.
  - Returns `CSS2Properties`: the wrapped element's style

* `qelement.prototype.style(properties)`  
  Sets all of the styles specified by `properties` to their respectively defined values.
  - `properties`: an object whose keys are CSS property names, and whose values are values to set  the styles of
  - Returns `this`

* `qelement.prototype.style(propname)`  
  Gets the value of the style specified by `propname`. Note: this function will also search for browser-extended versions of the specified property.
  - `propname`: the CSS property name to get the value of
  - Returns a string: the value of the CSS property

* `qelement.prototype.style(propname, ...)`  
  Sets the value of the style specified by `propname` to a concatenated string of the rest of the arguments. Note: this function will also search for browser-extended versions of the specified property.
  - `propname`: the CSS property name to set the value of
  - `...`: a bunch of strings to concatenate and set the property value with
  - Returns `this`

* `qelement.prototype.computedStyle()`  
  Gets the computed styles for the wrapped element.
  - Returns `CSS2Properties`: the computed styles

* `qelement.prototype.computedStyle(propname)`  
  Gets the computed style for property `propname` of the wrapped element.
  - Returns a string: the computed style

* `qelement.prototype.validity()`  
  Gets the validity of the wrapped element.
  - Returns a string: the validity of the wrapped element

* `qelement.prototype.validity(type)`  
  Sets the validity of the wrapped element.
  - `type`: the new custom validity of the wrapped element
  - Returns `this`

* `qelement.prototype.selected()`  
  **Only works on `HTMLSelectElement`s**. Gets the selected index of the wrapped element.
  - Returns a number: the selected index of the wrapped element

* `qelement.prototype.selected(i)`  
  **Only works on `HTMLSelectElement`s**. Sets the selected index of the wrapped element.
  - Returns `this`

* `qelement.prototype.clearChildren()`  
  Removes all the children from the wrapped element.
  - Returns `this`

* `qelement.prototype.hasChildren`  
  A getter for if the wrapped element contains any children.

* `qelement.prototype.focus()`  
  Sets the focus to the wrapped element.
  - Returns `this`

* `qelement.prototype.blur()`  
  Removes the focus from the wrapped element.
  - Returns `this`

* `qelement.prototype.attr(key)`  
  Gets the attribute of `key` from the wrapped element.
  - `key`: the name of the attribute to get
  - Returns a string: the selected key

* `qelement.prototype.attr(key, value)`  
  Sets the attribute of `key` of the wrapped element with the value `value`.
  - `key`: the name of the attribute to set
  - `value`: the value to set the attribute to
  - Returns `this`

* `qelement.prototype.hasExtension(key)`  
  Returns if the wrapped element has been extended with the key `key`.
  - Returns a boolean: has the wrapped element been extended with `key`?

* `qelement.prototype.extendEm(key)`  
  Gets the wrapped element's extended value of `key`.
  - `key`: extension key
  - Returns a value: the value from the wrapped element's extension of `key`

* `qelement.prototype.extendEm(key, value)`  
  Sets the wrapped element's extended value of `key` to `value`.
  - `key`: key to extend the wrapped element with
  - `value`: value to extend the wrapped element with
  - Returns `this`

* `qelement.prototype.href()`  
  Gets the `href` attribute from the wrapped element.
  - Returns a string: the `href` attribute

* `qelement.prototype.href(value, [addListener])`  
  Sets the `href` attribute of the wrapped element, and if the element is not an `HTMLAnchorElement` and `[addListener]` is undefined, or `[addListener]` is true, adds an onclick event handler to change the page to the `href` attribute.
  - `value`: the value to set the `href` attribute to
  - `[addListener]`: forces the function to either add or skip adding an onclick event handler to the element to navigate the page manually

* `qelement.prototype.scroll()`  
  Gets the wrapped element's scroll position.
  - Returns an object:
    - `x`: the amount scrolled along the x axis
    - `y`: the amount scrolled along the y axis

* `qelement.prototype.scroll([x], [y])`  
  Sets the wrapped element's scroll position.
  - `[x]`: the x axis value to set
  - `[y]`: the y axis value to set
  - Returns `this`

* `qelement.prototype.clientRect`  
  A getter for the wrapped element's bounding client rect.

* `qelement.prototype.offsetBottom`  
  A getter for the wrapped element's bottom offset from its parent node.

* `qelement.prototype.offsetTop`  
  A getter for the wrapped element's top offset from its parent node.

* `qelement.prototype.offsetLeft`  
  A getter for the wrapped element's left offset from its parent node.

* `qelement.prototype.offsetRight`  
  A getter for the wrapped element's right offset from its parent node.