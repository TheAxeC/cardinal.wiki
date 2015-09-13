### Binding classes and methods

Methods below can be used to define classes and methods to the VM.

* **cardinalDefineClass** defines a class from the host application.
* **cardinalDefineDestructor** defines a destructor on a class
* **cardinalDefineMethod** defines a method on a class.
* **cardinalDefineStaticMethod** defines a static method on a class.

#### Binding classes

Defines a new class *classname* of size *size* in bytes. 
If the class already exists, nothing will be done.
An optional parent class can be provided *parent*, this parameter should be NULL. 
If there is no parent class
```
void cardinalDefineClass(CardinalVM* vm, const char* module, const char* className, size_t size, const char* parent);
```

A foreign method from which it is possible to interact with a script
```
typedef void (*cardinalForeignMethodFn)(CardinalVM* vm);
```
A method used to define destructors on bounded classes
```
typedef void (*cardinalDestructorFn)(void* obj);
```

#### Binding methods

Defines a destructor *destructor* for the given class. 
All instances of class *className* will call the destructor when the GC decides to destroy the object. The exact timing of the destruction can not be known. The destructors purpose is to clean up any manual memory from an instance of *className*.
```
void cardinalDefineDestructor(CardinalVM* vm, const char* module, const char* className, cardinalDestructorFn destructor);
```

Defines a foreign method implemented by the host application. Looks for a
class named *className* in module [module] to bind the method to. If not found, it will
be created automatically.

Defines a method on that class with *signature*. If a method already exists
with that signature, it will be replaced. When invoked, the method will call
*method*.
```
void cardinalDefineMethod(CardinalVM* vm, const char* module, const char* className,
                            const char* signature,
                            cardinalForeignMethodFn methodFn);
```

Defines a static foreign method implemented by the host application. Looks
for a class named *className* in module *module* to bind the method to. If not found, it
will be created automatically.

Defines a static method on that class with *signature*. If a method already
exists with that signature, it will be replaced. When invoked, the method
will call *method*.
```
void cardinalDefineStaticMethod(CardinalVM* vm, const char* module, const char* className,
                            const char* signature,
                            cardinalForeignMethodFn methodFn);
```

### Method arguments and returns:

Below methods can come in handy when trying to add methods to classes
defined within the scripting language.

* **cardinalGetArgument** receive an argument from the VM
* **cardinalReturnValue** returns a value from a foreign method
* **cardinalGetArgumentDouble** receive a double argument from the VM
* **cardinalGetArgumentString** receive a string argument from the VM
* **cardinalReturnDouble**  returns a double from a foreign method
* **cardinalReturnNull** returns null from a foreign method
* **cardinalReturnString** returns a string from a foreign method
* **cardinalReturnBool** returns a bool from a foreign method

The following functions read one of the arguments passed to a foreign call.
They may only be called while within a function provided to **cardinalDefineMethod** or **cardinalDefineStaticMethod** that Cardinal has invoked.

They retreive the argument at a given index which ranges from 0 to the number
of parameters the method expects. The zeroth parameter is used for the
receiver of the method. For example, given a foreign method "foo" on String
invoked like:
```
     "receiver".foo("one", "two", "three")
```
The foreign function will be able to access the arguments like so:
```
     0: "receiver"
     1: "one"
     2: "two"
     3: "three"
```
It is an error to pass an invalid argument index.

#### Method arguments

Reads an argument for a foreign call. This must only be called within
a function provided to *cardinalDefineMethod*. Retrieves the argument at *index*
which ranges from 0 to the number of parameters the method expects - 1.
```
CardinalValue* cardinalGetArgument(CardinalVM* vm, int index);
```

Reads an numeric argument for a foreign call. This must only be called within
a function provided to *cardinalDefineMethod*. Retrieves the argument at *index*
which ranges from 0 to the number of parameters the method expects - 1.
```
double cardinalGetArgumentDouble(CardinalVM* vm, int index);
```

Reads an string argument for a foreign call. This must only be called within
a function provided to *cardinalDefineMethod*. Retrieves the argument at *index*
which ranges from 0 to the number of parameters the method expects - 1.

The memory for the returned string is owned by Udog. You can inspect it
while in your foreign function, but cannot keep a pointer to it after the
function returns, since the garbage collector may reclaim it.
```
const char* cardinalGetArgumentString(CardinalVM* vm, int index);
```

Reads a boolean argument for a foreign call. Returns false if the argument
is not a boolean.
```
bool cardinalGetArgumentBool(CardinalVM* vm, int index);
```

#### Method returns

The following functions provide the return value for a foreign method back
to Udog. Like above, they may only be called during a foreign call invoked
by Udog.

If none of these is called by the time the foreign function returns, the
method implicitly returns `null`. Within a given foreign call, you may only
call one of these once. It is an error to access any of the foreign calls
arguments after one of these has been called.

Provides a return value for a foreign call. This must only be called
within a function provided to *cardinalDefineMethod*. Once this is called, the
foreign call is done, and no more arguments can be read or return calls made.
```
void cardinalReturnValue(CardinalVM* vm, CardinalValue* val);
```

Provides a numeric return value for a foreign call. This must only be called
within a function provided to *cardinalDefineMethod*. Once this is called, the
foreign call is done, and no more arguments can be read or return calls made.
```
void cardinalReturnDouble(CardinalVM* vm, double value);
```

Provides a string return value for a foreign call. This must only be called
within a function provided to *cardinalDefineMethod*. Once this is called, the
foreign call is done, and no more arguments can be read or return calls made.

The *text* will be copied to a new string within Udog's heap, so you can
free memory used by it after this is called. If *length* is non-zero, Udog
will copy that many bytes from *text*. If it is -1, then the length of
*text* will be calculated using `strlen()`.
```
void cardinalReturnString(CardinalVM* vm, const char* text, int length);
```

Provides a boolean return value for a foreign call. This must only be called
within a function provided to *cardinalDefineMethod*. Once this is called, the
foreign call is done, and no more arguments can be read or return calls made.
```
void cardinalReturnBool(CardinalVM* vm, bool value);
```

Provides a null return value for a foreign call. This must only be called
within a function provided to *cardinalDefineMethod*. Once this is called, the
foreign call is done, and no more arguments can be read or return calls made.
```
void cardinalReturnNull(CardinalVM* vm);
```