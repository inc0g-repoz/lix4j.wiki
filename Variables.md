Either in a script body or a function body two types of variables can be used:
- **static** – remains at the same address during the script life-cycle and can be accessed without lookups in the varpool.
- **non-static** – simply a local-scope, it gets used by a function and cleared out by JVM.

Unlike non-static, static variables don't require lookups through the varpool inside an execution context instance, which means accessing and mutating can be an O(1) operation. However, using static variables in a multithreaded environment may lead to concurrency between multiple threads trying to access or mutate the same variable. More than that, recursive algorithms may change the same variable while accessing it in a few different fragments of the code used.
```js
static var STATIC_SCRIPT = 1; // nice
var NON_STATIC_SCRIPT = 1; // not recommended

function foo() {
    static var STATIC_FUNC = 1; // use discretion
    var NON_STATIC_FUNC = 1; // nice
}
```
The keyword "**var**" may not be used in the example scripts, but it's recommended to indicate variables explicitly.