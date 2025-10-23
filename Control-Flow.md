[VOID]: https://github.com/inc0g-repoz/lix4j/blob/main/src/com/github/inc0grepoz/lix4j/util/ControlFlow.java

### Function Declaration
Functions are declared without types and may return values, if needed, or [VOID].
```js
function foo() {
    return; // VOLD is returned
}

function bar() {} // also returns VOID

function value() {
    return 0; // an integer (narrowed to byte) is returned
}
```
Functions, as well as different control flow structures, may be declared followed by either blocks or statements. For instance, you can make a compact function in one line for doing simple arithmetic calculations, recursion, et cetera.
```js
function block_of_code(n) {
    if (n == 1) return 1;
    return n * block_of_code(n - 1);
}

function one_liner(n) return n == 1 ? 1 : n * one_liner(n - 1);
```
Parameters in function signatures should be listed separated by a comma without modifiers.
```js
function foo(x, y, z) return;
```

### Conditional Execution
```js
if (condition1) {
    // ...
} else if (condition2 || condition3) {
    // ...
} else {
    // ...
}
```

### Looping
The classic for-loops used in most of the C-like languages come with three optional statements in parenthesis:
- an initialization (some parameter to update during the loop execution);
- a test condition (typically a boolean expression);
- an updation statement (for updating the initialized parameter in the first statement).

Same as in standard C-like languages, test condition is considered `true`, if it's not `false`, obviously, but also if it's not a default value, e.g. `null` for objects or `0` for numbers.
```js
array = new_array("java.lang.String", 10);

// The loop parameters, conditions and increments
// are all optional and may be left empty
for (i = 0; i < length(array); i++) {
    array[i] = "Array Element";
}
```
While-loops only require a test-condition to check it before executing the code.
```js
while (condition) {
    // ...
}
```
On the contrary, test-conditions may be checked after with do/while-loops.
```js
do {
    // ...
} while (condition);
```

### Error Handling
The try/catch construct allows you to handle runtime errors, preventing script termination due to uncaught exceptions.
```js
try {
    // ...
} catch (error) {
    // ...
}
```