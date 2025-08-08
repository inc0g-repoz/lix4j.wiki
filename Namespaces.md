Namespaces can be used for storing callable script units of the same name in different locations to avoid collisions. Use the keyword `namespace` to identify which namespace should be used for the code within a script file.
```cs
namespace math;
```
Any global functions or variables from that file can be referred to as `namespace::name` like in the example below.
```js
function main() {
    var result = math::pow(2, 2);
    println("2 to the power of 2 is " + result);
}
```