### Config file for the Scripting Engine

The config file for Cardinal can be found [here][config]

[config]:https://github.com/TheAxeC/Cardinal/blob/master/src/vm/cardinal_config.h
### Opcodes

Opcodes can be seen in [this file][opcodes]

[opcodes]:https://github.com/TheAxeC/Cardinal/blob/master/src/vm/cardinal_opcodes.h

### VM Internals

The construction of the VM can be found [here][vm]

[vm]:https://github.com/TheAxeC/Cardinal/blob/master/src/vm/cardinal_vm.h

### Garbage collector

For now, Cardinal uses a simple, naive Mark and sweep garbage collector.

The GC will first mark all objects that can be accessed from the current fiber, the current module, that are pinned, are host objects or belong to the compiler.

Afterwards the GC will remove all objects it couldn't reach.