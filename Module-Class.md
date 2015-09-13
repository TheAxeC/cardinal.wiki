## The ``Module`` class

Represents a module which can be defined by a file, or by the module keyword:

``` dart
module name {

}
```

Modules can also be anonymous:
```dart
var a = module {

}
```

The body of a module has the same rules as the top level of a file.

### Static Methods

#### current
Returns the current executing module.

#### saveModule(module, name)
Saves the module as the given name, so it can be requested later.

#### importModule(name)
Checks if a module with the given name exists, if so, it returns that module.
If not, it will check if there is a file that can be loaded with that name.
If not, it will create a new module and return that module.

### Methods

#### importModule
imports the actual module, it executes the main body.

#### [variable] operator
Used to receive the contents of a specific variable.
If the variable doesn't exist, the value null is returned.
This operator can be used in two ways.
```dart
var module = somePredefinedModule
// searches for a variable called A
module["A"]
// or
module::A
```
``module::A`` is syntactic sugar for ``module["A"]``.

#### [variable]=(value) operator
Used to set the contents of a specific variable.
If the variable doesn't exist, it creates a new variable and sets the contents.
This operator can be used in two ways.
```dart
var module = somePredefinedModule
// searches for a variable called A
var A = module["A"]
// or
A = module::A
```
``module::A`` is syntactic sugar for ``module["A"]``.

#### toString
The String representation of the given module.

#### count
The number of defined variables in the module.