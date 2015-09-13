### Variables

Variables are named `slots` on the stack. New variables can be defined using the `var ` keyword.
```dart
var someVar = 10
```
This creates a new variable and initialises it with the expression after the `=`. If there is not `=`, it is initialised to null.

Variables use the simple assignment.
``` dart
someVar = 15
```
The contents of `someVar` are set to `15`.

#### Scope

The blocks in Thunderdog define the scope

Once the `}` from a certain block is encountered all variables declared within that block will be deleted.
Variables declared in the file (top level of the script) are `top-level` or `global variables`. All other variables are `local variables`.
Declaring a variable in an inner scope with the same name as an outer one is called `shadowing` and is not an error (although it's not something you likely intend to do much).

