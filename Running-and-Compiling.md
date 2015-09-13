Some functions can return an error code: ``UDogLangResult``.

Possible errors are:
* Compile error ``UDOG_COMPILE_ERROR``
* Runtime error ``UDOG_RUNTIME_ERROR``
* No error, succes running ``UDOG_SUCCESS``

### Running and compiling source

Compiles and runs the string of source in the given VM
```
UDogLangResult udogInterpret(UDogVM* vm, const char* sourcePath, const char* source);
```

#### Running source

Runs a fiber loaded with a function [val] in the virtual machine [vm].
```
UDogLangResult udogRunFunction(UDogVM* vm, UDogValue* val);
```
Runs [source], a string of UDog source code in a new fiber in [vm].
```
UDogLangResult udogInterpretModule(UDogVM* vm, const char* sourcePath, const char* source, const char* module);
```
#### Compiling source

Compiles [source], a string of UDog source code, to an [ObjFn] that will
execute that code when invoked.
```
UDogValue* udogCompileScript(UDogVM* vm, const char* sourcePath, const char* source);
```

Compiles [source], a string of UDog source code, to an [ObjFn] that will
execute that code when invoked.
```
UDogValue* udogCompileScriptModule(UDogVM* vm, const char* sourcePath, const char* source, const char* module);
```

### Bytecode loading and saving

Loads [source], a string of UDog byte code, to an [ObjFn] that will
execute that code when invoked.
```
UDogValue* udogLoadByteCode(UDogVM* vm, const char* sourcePath, const char* source);
```
Saves the entire state of the VM to a string
The value has to be released by the host application
```
UDogValue* udogSaveByteCode(UDogVM* vm);
```

### Debug Mode

Sets the debug mode of the VM [vm] to boolean value [set]
```
void udogSetDebugMode(UDogVM* vm, bool set);
```