The Embedded C-API for Cardinal.

### VM creation:

``CardinalVM`` contains all data from the VM.

``CardinalValue`` represents an exposed object from the VM

#### VM Configuration

The VM uses a configuration struct which contains the required data to start up:
CardinalConfiguration:

* reallocateFn: default NULL
    * void* (*cardinalReallocateFn)(void* memory, size_t oldSize, size_t newSize)
    * The callback Cardinal will use to allocate, reallocate, and deallocate memory.
* printFn: default NULL
    * int (*cardinalPrintCallBack)(const char* format, ...)
    * The callback function used for the printing
* debugCallback: default NULL
    * void (*cardinalCallBack) (CardinalVM* vm)
    * The callback function used for the debugger
* loadModuleFn: default NULL
    * CardinalValue* (*cardinalLoadModuleFn)(CardinalVM* vm, const char* name)
    * The callback Udog uses to load a module.
    * If a module with the given name could not be found by the embedder, it should return NULL and Udog will report that as a runtime error.
* heapGrowthPercent: default 0
	* Cardinal will grow (and shrink) the heap automatically as the number of bytes
	remaining in use after a collection changes. This number determines the
	amount of additional memory Cardinal will use after a collection, as a
	percentage of the current heap size.
       * default to 50
* minHeapSize: default 0
	* This can be used to ensure that the heap does not get too small, which can
        in turn lead to a large number of collections afterwards as the heap grows
	back to a usable size.
        * defaults to 1mb
* initialHeapSize: default 0
	* The number of bytes Cardinal will allocate before triggering the first garbage
	collection.
	* defaults to 10MB.
* rootDirectory: default NULL
    * The root directoy
* stackMax: default 0
	* Maximum stack size
	* defaults to 1mb
* callDepth: default 0
	* Maximum call depth size
	* defaults to 255

#### Creation functions

Creates a new Cardinal virtual machine using the given [configuration]. Cardinal
will copy the configuration data, so the argument passed to this can be
freed after calling this. If [configuration] is `NULL`, uses a default
configuration.
```
CardinalVM* cardinalNewVM(CardinalConfiguration* configuration);
```
Disposes of all resources is use by [vm], which was previously created by a
call to [cardinalNewVM].
```
void cardinalFreeVM(CardinalVM* vm);
```
The following functions sets the root directory:
```
void setRootDirectory(CardinalVM* vm, const char* path);
```
