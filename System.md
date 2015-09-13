### The ``System`` Class

The System class contains several methods that can be used for general usages.

#### Deassemble
```dart
System.deassemble(function)
```
This instruction will give out a string containing the deassembled code from the given function.

#### Run
```dart
System.run(src)
System.run(param, src)
```
This method will evaluate the given source string and return a fiber loaded with the compiled source.
The param argument is a string containing the string representation of all parameters delimited by a ``,``. For example: "first, second".

#### Garbage collector
``` dart
System.setGC(bool)
System.collect()
System.printGC()
```

``setGC`` has the ability to enable or disable the Garbage collector. This is useful when trying to run real-time code. ``collect`` will instruct the VM to collect garbage. ``printGC`` will print out garbage collector statistics.

#### Host objects
```dart
System.getHostObject(key)
System.setHostObject(key, value)
```

``getHostObject(key)`` will look up the host object with the given key and return that object. ``setHostObject(key, value)`` will set the content of the host object with the given key, to the given value.