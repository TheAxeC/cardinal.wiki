### What is the purpose of Thunderdog

The primary purpose of Thunderdog is to be an small embeddable scripting language within the TheUnderdog Game Engine. 

### Why is the language Class-based

Object oriented programming is very useful for scripting purposes.
You can modulate a certain game object quite easily with classes.
It is also keeps the code nice and clean.

You can easily see what belongs to what class.

### Why compile to bytecode?
The short answer is that bytecode is a nice trade-off between performance and simplicity. Also:

* Many devices like iPhones and game consoles don't allow executing code generated at runtime, which rules out just-in-time compilation.

* I think fibers are a really powerful tool, and implementing them is straightforward in a bytecode VM that doesn't use the native stack. Implementing full concurrent programming exponentially increases the complexity of a scripting language.

### Why is the VM stack based

There are two types of VM's. Stack based VM's usually have small instructions whose operands work on the top of the stack. This means you have instructions to push and pop things off the stack.

Register based VM's have big instructions (usually 32 bits) that contain both an opcode and a couple of numbers indicating where in the stack the operands can be found. This is cool because it means, that, for example, this Lua statement:
```lua
a = b + c
```
Is one instruction. In a stack-based language, it would be four—push b, push c, add, store a. (Though note that in both cases you've got 32 total bits of code.)

Lua used to be stack-based and switched to register-based and got a speed boost. 

However, in Thunderdog nearly everything is a method call. Meaning we need to juggle with the stack a lot. The calling convention for methods requires all of their parameters to be at the top of the caller's stack so that they can become bottom of the callee's stack frame window.

It may be worth having dedicated instructions for arithmetic that special case the built-in types before falling back to user-defined operator methods (which I assume is what Lua does since they added operator overloading late in the language's development). If that happens, it may be possible to switch to register-based.

However having those dedicated instructions as well as having a register-based VM adds quite a lot of complexity to the scripting language. 

### How fast is the VM

Thunderdog can compete with languages like lua. However lua hashmaps are very optimized, this is not the case in Thunderdog. Most performance comes from language design decisions. While it's dynamically typed and dispatched, classes are relatively statically defined. That makes a lot of things much easier. Other languages have a much more mutable object model, and cannot change that without breaking lots of existing code. Lua is very alike to Thunderdog. However lua is even more dynamic and tries very hard to be compatible across a wide range of hardware and compilers. If you have a C89 compiler for it, odds are very good that you can run Lua on it.

#### Nan tagging 
Thunderdog uses a technique called **[NaN-tagging][nan]**. This makes sure that any value is very compact and small. All values are stored internally as small, eight-byte double-precision floats. This is also the type used for Numbers and doesn't require conversion. 

To store values of other types, it turns out there's a ton of unused bits in a NaN double. You can stuff a pointer for heap-allocated objects, with room left over for special values like true, false, and null. This means numbers, bools, and null are unboxed. It also means an entire value is only eight bytes, the native word size on 64-bit machines. Smaller = faster when you take into account CPU caching and the cost of passing values around.

#### Object layout
Every object is an instance of a class. Classes in turn have a well-defined syntax, and cannot be modified. In addition, fields are private to the class.

Put all of that together and it means you can determine at compile time exactly how many fields an object has and what they are. In other languages, when you create an object, you allocate some initial memory for it, but that may have to be reallocated multiple times as fields are added and the object grows.

Likewise, when you access a field in other languages, the interpreter has to look it up by name in a hash table in the object, and then maybe walk its inheritance chain if it can't find it. It must do this every time since fields may be added freely. In Thunderdog, field access is just accessing a slot in the instance by an offset known at compile time: it's just adding a few pointers.

#### Copy down inheritance
Inheritance hierarchy is **static and fixed** at class definition time. This means that we can copy down all inherited methods in the subclass when it's created since we know those will never change. Method dispatch then just requires locating the method in the class of the receiver.

#### Computed gotos

The VM uses computed goto's to process the bytecode. An other solution would have been a switch statement. However, a switch is more like an list of if-statements. The exact reason is explained in **[this great website][goto]**

#### Single pass compiler
Compile time is a relatively small component of a language's performance: code only has to be compiled once but a given line of code may be run many times. However, fast compilation helps with startup speed—the time it takes to get anything up and running.

The compiler is modeled after Lua's compiler. Instead of tokenizing and then parsing to create a bunch of AST structures which are then consumed and deallocated by later phases, it emits code directly during parsing. This means it does minimal memory allocation during a parse and has very little overhead.

[nan]: https://github.com/TheAxeC/ThunderDog-Script/blob/master/src/vm/udog_value.h
[goto]: http://eli.thegreenplace.net/2012/07/12/computed-goto-for-efficient-dispatch-tables/