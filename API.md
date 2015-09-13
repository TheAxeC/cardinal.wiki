The Embedded C-API for Thunderdog script.

### VM creation:

``UDogVM`` contains all data from the VM.

``UDogValue`` represents an exposed object from the VM

#### VM Configuration

The VM uses a configuration struct which contains the required data to start up:
UDogConfiguration:

* reallocateFn: default NULL
    * void* (*udogReallocateFn)(void* memory, size_t oldSize, size_t newSize)
    * The callback UDog will use to allocate, reallocate, and deallocate memory.
* printFn: default NULL
    * int (*udogPrintCallBack)(const char* format, ...)
    * The callback function used for the printing
* debugCallback: default NULL
    * void (*udogCallBack) (UDogVM* vm)
    * The callback function used for the debugger
* loadModuleFn: default NULL
    * UDogValue* (*udogLoadModuleFn)(UDogVM* vm, const char* name)
    * The callback Udog uses to load a module.
    * If a module with the given name could not be found by the embedder, it should return NULL and Udog will report that as a runtime error.
* heapGrowthPercent: default 0
	* UDog will grow (and shrink) the heap automatically as the number of bytes
	remaining in use after a collection changes. This number determines the
	amount of additional memory UDog will use after a collection, as a
	percentage of the current heap size.
       * default to 50
* minHeapSize: default 0
	* This can be used to ensure that the heap does not get too small, which can
        in turn lead to a large number of collections afterwards as the heap grows
	back to a usable size.
        * defaults to 1mb
* initialHeapSize: default 0
	* The number of bytes UDog will allocate before triggering the first garbage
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

Creates a new UDog virtual machine using the given [configuration]. UDog
will copy the configuration data, so the argument passed to this can be
freed after calling this. If [configuration] is `NULL`, uses a default
configuration.
```
UDogVM* udogNewVM(UDogConfiguration* configuration);
```
Disposes of all resources is use by [vm], which was previously created by a
call to [udogNewVM].
```
void udogFreeVM(UDogVM* vm);
```
The following functions sets the root directory:
```
void setRootDirectory(UDogVM* vm, const char* path);
```
