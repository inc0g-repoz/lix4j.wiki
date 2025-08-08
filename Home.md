[icon]: https://raw.githubusercontent.com/inc0g-repoz/lix4j/refs/heads/main/src/assets/icon.png

[//]: # (Colors: https://github.com/orgs/community/discussions/31570)
[//]: # (Blockquotes: [!NOTE] [!TIP] [!IMPORTANT] [!WARNING] [!CAUTION])

# ![icon] LIX4J
This wiki gives you information on how to use LIX4J inside your projects and how to write scripts in it's language.

### Syntax
The language used by LIX4J is designed to look similar to C-like languages, which means any script in an abstract syntax tree before it's passed to the compiler by the engine looks somewhat like the pseudocode below.
```
// Root
operand operator operand; // chained expressions

// Inside a block followed by a control flow construct
construct (parameter) {
    operand operator operand; // chained expressions
}

// As a statement followed by a control flow construct
construct (parameter) operand operator operand; // chained expressions
```
Most of the things are in many senses same as Java, but the LIX4J language<br>
– is not object-oriented;<br>
– doesn't have strict typing and types next to variable declarations in general;<br>
– uses function references instead of lambda expressions;<br>
– dependencies are included using the keyword "include" followed by a relative filepath;<br>
– some constructs are missing, e.g. switch/case;<br>
– static class members can only be reflected.<br>

And here is an example of how function references are used.
```js
function handler(value) {
    println(value);
}

function different_function() {
    list.forEach(this::handler);

    reference = this::handler;
    list.forEach(reference);
}
```
In LIX4J `this` is an unnecessary explicification of something's belonging to the namespace where it's mentioned. It can be replaced by a different namespace.
```js
list.forEach(lists::handler);
```