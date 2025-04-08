### Blocks and statements
All constructs may be declared followed by either blocks or statements.
```js
// Block
function foo() {
    return;
}

// Statement
function bar() return;
```

### if/else construct
```js
if (condition1) {
    // ...
} else if (condition2 || condition3) {
    // ...
} else {
    // ...
}
```

### try/catch construct
```js
try {
    // ...
} catch (error) {
    // ...
}
```

### for-loops
```js
array = new_array("java.lang.String", 10);

// The loop parameters, conditions and increments
// are all optional and may be left empty
for (i = 0; i < length(array); i++) {
    array[i] = "Array Element";
}
```

### while-loops
```js
while (condition) {
    // ...
}
```

### function value return
```js
// No value, FlowControl.VOID value is returned
function foo() {
    return;
}

// An integer is returned
function bar() {
    return 0;
}
```