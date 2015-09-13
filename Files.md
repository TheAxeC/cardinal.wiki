You most likely want to write multi-file programs.
For this, Thunderdog implements a module system.

A file containing Thunderdog code is packed into a `module`.
There is no one global scope. So different files may contain top-level variables with the same name.

### Importing

``` dart
import "hello" for variable
```

The ``for variable`` is optional.
This statement will search for a file named "hello.tus", import the file into a module called "hello". And execute that file. The for keyword will define that module as a variable within the script.

The import can appear anywhere a variable declaration is allowed. Even inside blocks (inside if-statements and such).

### Executing a module

Once we have the source code for a module, we need to run it. First, the VM takes the fiber that is executing the import statement in the importing module and pauses it.

Then it creates a new module object—a new fresh top-level scope, basically—and a new fiber. It executes the new module's code in that fiber and scope. The module can run whatever imperative code it wants and define whatever top-level variables it wants.

When the module's code is done being executed and its fiber completes, the suspended fiber for the importing module is resumed. This suspending and resuming is recursive. So, if "a" imports "b" which imports "c", both "a" and "b" will be suspended while "c" is running. When "c" is done, "b" is resumed. Then, when "b" completes, "a" is resumed.

Think of it like traversing the tree of imports, one node at a time. At any given point in time, only one module's code is running.

### Shared imports

Consider the following program:
``` dart
// main.tus
import "a"
import "b"

// a.tus
import "c"

// b.tus
import "c"
```

Here, "a" and "b" both want to use "shared". If "shared" defines some top-level state, we only want a single copy of that in memory. To handle this, a module's code is only executed the first time it is loaded. After that, importing the module again just looks up the previously loaded module.

### Cyclic imports

You can even have cycles in your imports, provided you're a bit careful with them. The loading process is:

1. See if we have already created a module with the given name.
2. If so, use it.
3. Otherwise, create a new module with the name and store it in the module registry.
4. Create a fiber for it and execute its code.

Note the order of the last two steps. When a module is loaded, it is added to the registry before it is executed. This means if an import for that same module is reached while the module itself or one of its imports is executing, it will be found in the registry and the cycle is short-circuited.

``` dart
// main.tus
import "a"

// a.tus
IO.println("start a")
import "b"
var A = "cool"
IO.println("A is now defined")
IO.println("end a")

// b.tus
IO.println("start b")
import "a" for Include
IO.println(Include::A) //tries to access the variable A from a.tus
IO.println("end b")
```
Upon executing the program, the following is printed:
``` dart
start a
start b
null // A didn't exist when b was being processed
end b
A is now defined
end a
```

Thunderdog makes cyclic imports possible, but the programmer still needs to be careful when he/she uses cyclic imports
