### Objects

#### General

Flush/remove all host objects
```
void udogFlushHostObjects(UDogVM* vm);
```
Get a top-level variable from a given module
```
UDogValue* getModuleVariable(UDogVM* vm, const char* module, const char* variable);
```

#### Creating new objects

Create a new value with no contents
```
UDogValue* udogCreateValue(UDogVM* vm);
```
Will create an object with name [className].
signature is the correct template for new eg. new(_,_)
```
UDogValue* udogCreateObject(UDogVM* vm, const char* module, const char* className, const char* signature, int args, ...);
```
Bind the object to the VM as an instance
```
UDogValue* udogBindObject(UDogVM* vm, const char* module, const char* className, void* obj, size_t size);
```
Will create a number with value [num]
```
UDogValue* udogCreateNumber(UDogVM* vm, double num);
```
Will create a bool with value [val]
```
UDogValue* udogCreateBool(UDogVM* vm, bool val);
```
Will create a string with string [text] of length [length].
```
UDogValue* udogCreateString(UDogVM* vm, const char* text, int length);
```

#### Getting objects

Get the object as a ``void*``. 
This assumes that the object is an instance.
```
void* udogGetInstance(UDogVM* vm, UDogValue* val);
```
Get the object as a bool
```
bool udogGetBoolean(UDogVM* vm, UDogValue* val);
```
Get the object as a number
```
double udogGetNumber(UDogVM* vm, UDogValue* val);
```
Get the object as a const char*
```
const char* udogGetString(UDogVM* vm, UDogValue* val);
```

#### Releasing objects

Release's a host object
```
void udogReleaseObject(UDogVM* vm, UDogValue* val);
```

#### Method calling

Get a method from the VM
```
UDogValue* udogGetMethod(UDogVM* vm, const char* module, const char* variable, const char* signature);
```
Get a method from the VM with an host object
```
UDogValue* udogGetMethodObject(UDogVM* vm, const char* module, UDogValue* variable, const char* signature);
```
Call a created method
```
UDogValue* udogCall(UDogVM* vm, UDogValue* method, int args, ...);
```

#### Create a module

Creates a module if it did not exist yet
```
void createModule(UDogVM* vm, const char* name);
```

#### Remove from the VM

Removes a module or does nothing if it does not exist
```
void removeModule(UDogVM* vm, const char* name);
```
Removes a variable from the VM
```
void udogRemoveVariable(UDogVM* vm, const char* module, const char* variable);
```
Get a method from the VM
```
void udogRemoveMethod(UDogVM* vm, const char* module, const char* variable, const char* signature);
```
Get a method from the VM with an host object
```
void udogRemoveMethodObject(UDogVM* vm, UDogValue* variable, const char* signature);
```

#### Lists and Maps

The following functions allows the host to create and manipulate lists and maps.

##### Lists

Creates a new list
```
UDogValue* udogCreateObjectList(UDogVM* vm);
```
Adds an element to the list
```
void udogObjectListAdd(UDogVM* vm, UDogValue* list, UDogValue* variable);
```
##### Maps

Creates a new map
```
UDogValue* udogCreateObjectMap(UDogVM* vm);
```
Adds an element to the map
```
void udogObjectMapSet(UDogVM* vm, UDogValue* list, UDogValue* key, UDogValue* val);
```