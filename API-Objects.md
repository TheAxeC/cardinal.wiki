### Objects

#### General

Flush/remove all host objects
```
void cardinalFlushHostObjects(CardinalVM* vm);
```
Get a top-level variable from a given module
```
CardinalValue* getModuleVariable(CardinalVM* vm, const char* module, const char* variable);
```

#### Creating new objects

Create a new value with no contents
```
CardinalValue* cardinalCreateValue(CardinalVM* vm);
```
Will create an object with name [className].
signature is the correct template for new eg. new(_,_)
```
CardinalValue* cardinalCreateObject(CardinalVM* vm, const char* module, const char* className, const char* signature, int args, ...);
```
Bind the object to the VM as an instance
```
CardinalValue* cardinalBindObject(CardinalVM* vm, const char* module, const char* className, void* obj, size_t size);
```
Will create a number with value [num]
```
CardinalValue* cardinalCreateNumber(CardinalVM* vm, double num);
```
Will create a bool with value [val]
```
CardinalValue* cardinalCreateBool(CardinalVM* vm, bool val);
```
Will create a string with string [text] of length [length].
```
CardinalValue* cardinalCreateString(CardinalVM* vm, const char* text, int length);
```

#### Getting objects

Get the object as a ``void*``. 
This assumes that the object is an instance.
```
void* cardinalGetInstance(CardinalVM* vm, CardinalValue* val);
```
Get the object as a bool
```
bool cardinalGetBoolean(CardinalVM* vm, CardinalValue* val);
```
Get the object as a number
```
double cardinalGetNumber(CardinalVM* vm, CardinalValue* val);
```
Get the object as a const char*
```
const char* cardinalGetString(CardinalVM* vm, CardinalValue* val);
```

#### Releasing objects

Release's a host object
```
void cardinalReleaseObject(CardinalVM* vm, CardinalValue* val);
```

#### Method calling

Get a method from the VM
```
CardinalValue* cardinalGetMethod(CardinalVM* vm, const char* module, const char* variable, const char* signature);
```
Get a method from the VM with an host object
```
CardinalValue* cardinalGetMethodObject(CardinalVM* vm, const char* module, CardinalValue* variable, const char* signature);
```
Call a created method
```
CardinalValue* cardinalCall(CardinalVM* vm, CardinalValue* method, int args, ...);
```

#### Create a module

Creates a module if it did not exist yet
```
void createModule(CardinalVM* vm, const char* name);
```

#### Remove from the VM

Removes a module or does nothing if it does not exist
```
void removeModule(CardinalVM* vm, const char* name);
```
Removes a variable from the VM
```
void cardinalRemoveVariable(CardinalVM* vm, const char* module, const char* variable);
```
Get a method from the VM
```
void cardinalRemoveMethod(CardinalVM* vm, const char* module, const char* variable, const char* signature);
```
Get a method from the VM with an host object
```
void cardinalRemoveMethodObject(CardinalVM* vm, CardinalValue* variable, const char* signature);
```

#### Lists and Maps

The following functions allows the host to create and manipulate lists and maps.

##### Lists

Creates a new list
```
CardinalValue* cardinalCreateObjectList(CardinalVM* vm);
```
Adds an element to the list
```
void cardinalObjectListAdd(CardinalVM* vm, CardinalValue* list, CardinalValue* variable);
```
##### Maps

Creates a new map
```
CardinalValue* cardinalCreateObjectMap(CardinalVM* vm);
```
Adds an element to the map
```
void cardinalObjectMapSet(CardinalVM* vm, CardinalValue* list, CardinalValue* key, CardinalValue* val);
```