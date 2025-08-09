Namespaces can be used for storing callable script units of the same name in different locations to avoid collisions. Use the keyword `namespace` to identify which namespace should be used for the code within a script file.
```cs
// This namespace lasts until the EOF is reached
namespace user;

// The namespace below only lasts until the end of block is reached
namespace nest {

    function foo() {
        println("Hello from a nested namespace");
    }

}
```
Any global functions or variables from that file can be referred to as `namespace::name` like in the example below.
```js
function main() {
    user::nest::foo();
}
```