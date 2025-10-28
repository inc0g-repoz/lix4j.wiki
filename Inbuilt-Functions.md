Unlike regular functions these are not declared in script files and are implemented in Java.

Signature                   | Parameter Types    | Behavior
---                         | ---                | ---
class_for_name(class)       | (String)           | Returns the class by the specified classpath.
length(array)               | (Object[])         | Returns the length of the passed array.
new_array(class, length)    | (String, int)      | Returns a new array with specified component type and length.
new_instance(class, params) | (String, Object[]) | Returns a new instance constructed from the specified classpath and parameters.
no_instance(class)          | (String)           | Returns a new no-instance accessor created from the specified classpath.
print(object)               | (Object)           | Prints the passed object to STDOUT and returns it's value.
println(object)             | (Object)           | Prints the passed object to STDOUT and returns it's value.
sleep(time)                 | (int)              | Makes the executing thread sleep for the specified amount of time in milliseconds.
