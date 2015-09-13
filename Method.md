## The ``Method`` class

The ``Method`` allows you to store a method and call it later.

### Methods

#### Constructors

```dart
new()
new(methodName)
new(methodName, instance)
``` 
``new()`` creates a new method. ``new(methodName)`` creates a new method and loads it with methodName, a string. ``new(methodName, instance)`` creates a new method and loads it with methodName, a string, and with instance, an object.

#### loadCaller(instance)
Loads the method with the given instance, which is an object.

#### loadMethod(methodName)
Loads the method with the given methodName, which is a string.

#### toString
The string representation of the method, "methodName".

#### arity
Returns the arity of the loaded method.

#### call(...)
This method requires the class to be loaded with both a caller and a method.
Then you can use the ``call`` method with a variable amount of parameters to execute the method on the caller.