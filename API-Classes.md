### Binding classes and methods

Methods below can be used to define classes and methods to the VM.

* **udogDefineClass** defines a class from the host application.
* **udogDefineDestructor** defines a destructor on a class
* **udogDefineMethod** defines a method on a class.
* **udogDefineStaticMethod** defines a static method on a class.

#### Binding classes

Defines a new class *classname* of size *size* in bytes. 
If the class already exists, nothing will be done.
An optional parent class can be provided *parent*, this parameter should be NULL. 
If there is no parent class
```
void udogDefineClass(UDogVM* vm, const char* module, const char* className, size_t size, const char* parent);
```

A foreign method from which it is possible to interact with a script
```
typedef void (*udogForeignMethodFn)(UDogVM* vm);
```
A method used to define destructors on bounded classes
```
typedef void (*udogDestructorFn)(void* obj);
```

#### Binding methods

Defines a destructor *destructor* for the given class. 
All instances of class *className* will call the destructor when the GC decides to destroy the object. The exact timing of the destruction can not be known. The destructors purpose is to clean up any manual memory from an instance of *className*.
```
void udogDefineDestructor(UDogVM* vm, const char* module, const char* className, udogDestructorFn destructor);
```

Defines a foreign method implemented by the host application. Looks for a
class named *className* in module [module] to bind the method to. If not found, it will
be created automatically.

Defines a method on that class with *signature*. If a method already exists
with that signature, it will be replaced. When invoked, the method will call
*method*.
```
void udogDefineMethod(UDogVM* vm, const char* module, const char* className,
                            const char* signature,
                            udogForeignMethodFn methodFn);
```

Defines a static foreign method implemented by the host application. Looks
for a class named *className* in module *module* to bind the method to. If not found, it
will be created automatically.

Defines a static method on that class with *signature*. If a method already
exists with that signature, it will be replaced. When invoked, the method
will call *method*.
```
void udogDefineStaticMethod(UDogVM* vm, const char* module, const char* className,
                            const char* signature,
                            udogForeignMethodFn methodFn);
```

### Method arguments and returns:

Below methods can come in handy when trying to add methods to classes
defined within the scripting language.

* **udogGetArgument** receive an argument from the VM
* **udogReturnValue** returns a value from a foreign method
* **udogGetArgumentDouble** receive a double argument from the VM
* **udogGetArgumentString** receive a string argument from the VM
* **udogReturnDouble**  returns a double from a foreign method
* **udogReturnNull** returns null from a foreign method
* **udogReturnString** returns a string from a foreign method
* **udogReturnBool** returns a bool from a foreign method

The following functions read one of the arguments passed to a foreign call.
They may only be called while within a function provided to **udogDefineMethod** or **udogDefineStaticMethod** that UDog has invoked.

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
a function provided to *udogDefineMethod*. Retrieves the argument at *index*
which ranges from 0 to the number of parameters the method expects - 1.
```
UDogValue* udogGetArgument(UDogVM* vm, int index);
```

Reads an numeric argument for a foreign call. This must only be called within
a function provided to *udogDefineMethod*. Retrieves the argument at *index*
which ranges from 0 to the number of parameters the method expects - 1.
```
double udogGetArgumentDouble(UDogVM* vm, int index);
```

Reads an string argument for a foreign call. This must only be called within
a function provided to *udogDefineMethod*. Retrieves the argument at *index*
which ranges from 0 to the number of parameters the method expects - 1.

The memory for the returned string is owned by Udog. You can inspect it
while in your foreign function, but cannot keep a pointer to it after the
function returns, since the garbage collector may reclaim it.
```
const char* udogGetArgumentString(UDogVM* vm, int index);
```

Reads a boolean argument for a foreign call. Returns false if the argument
is not a boolean.
```
bool udogGetArgumentBool(UDogVM* vm, int index);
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
within a function provided to *udogDefineMethod*. Once this is called, the
foreign call is done, and no more arguments can be read or return calls made.
```
void udogReturnValue(UDogVM* vm, UDogValue* val);
```

Provides a numeric return value for a foreign call. This must only be called
within a function provided to *udogDefineMethod*. Once this is called, the
foreign call is done, and no more arguments can be read or return calls made.
```
void udogReturnDouble(UDogVM* vm, double value);
```

Provides a string return value for a foreign call. This must only be called
within a function provided to *udogDefineMethod*. Once this is called, the
foreign call is done, and no more arguments can be read or return calls made.

The *text* will be copied to a new string within Udog's heap, so you can
free memory used by it after this is called. If *length* is non-zero, Udog
will copy that many bytes from *text*. If it is -1, then the length of
*text* will be calculated using `strlen()`.
```
void udogReturnString(UDogVM* vm, const char* text, int length);
```

Provides a boolean return value for a foreign call. This must only be called
within a function provided to *udogDefineMethod*. Once this is called, the
foreign call is done, and no more arguments can be read or return calls made.
```
void udogReturnBool(UDogVM* vm, bool value);
```

Provides a null return value for a foreign call. This must only be called
within a function provided to *udogDefineMethod*. Once this is called, the
foreign call is done, and no more arguments can be read or return calls made.
```
void udogReturnNull(UDogVM* vm);
```