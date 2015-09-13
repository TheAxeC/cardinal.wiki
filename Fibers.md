## The ``Fiber`` class
A lightweight coroutine. Fibers make up the core of Thunderdog Script. 

They are a bit like threads except they are *cooperatively* scheduled. That means Thunderdog doesn't pause one fiber and switch to another until you tell it to. You don't have to worry about context switches at random times and all of the headaches those cause.

Fibers are managed entirely by Thunderdog, so they don't use OS thread resources, or require heavyweight context switches. They just need a bit of memory for their stacks. A fiber will get garbage collected like any other object when not referenced any more, so you can create them freely.
They are lightweight enough that you can, for example, have a separate fiber for each entity in a game. 

A new script will automatically be run in a fiber. 

Making new fibers is quite easy:
```dart
var fiber = new Fiber {
}
```
Fibers can be called, tried, run or yielded. 

Yields are a very interesting concept. They can make a program run concurrently, but it still is completely deterministic. There are no problems with synchronization. They make fibers into complete coroutines. A fiber can be yielded from anywhere in the call stack.

```dart
new Fiber {
    (1..10).all {|n| 
        Fiber.yield(n)
        return n > 2
    }
}
```

Using the try method, you can catch thrown Exceptions.

Using the run method, you can replace the current running fiber with a new fiber.

#### Passing values
You can provide a parameter list surrounded by | immediately after the opening brace of the body, like so:
```dart
new Fiber {|first, last|
    IO.println("first parameter: " + first)
    IO.println("second parameter: " + last)
}
```
It is also possible to pass variables to the fiber through a yield, see the yield function below.

#### Returning values
Using the return statement, fibers can return variables.
```dart
new Fiber {
    return 5
}
```

### Static Methods

#### abort(errorString)
Aborts the current fiber. An exception of type ``Exception`` will be thrown. The error message is the given string.

#### throw(exception)
Aborts the current fiber. The given exception will be thrown.

#### yield()
Pauses the current fiber and transfers control to the parent fiber. "Parent" here means the last fiber that was started using ``call`` or ``try`` and not ``run``.

If a yielded fiber is resumed by calling ``call()`` or ``run()`` with an argument, yield() returns that value.
```dart
var fiber = new Fiber {
  IO.print(Fiber.yield()) // "value"
}

fiber.call()        // Run until the first yield.
fiber.call("value") // Resume the fiber.
```

If there is no parent fiber to return to, this exits the interpreter. This can be useful to pause execution until the host application wants to resume it later.

#### yield(_)
Similar to Fiber.yield but provides a value to return to the parent fiber's call.
```dart
var fiber = new Fiber {
  Fiber.yield("value")
}

IO.print(fiber.call()) // "value"
```
#### current
The currently executing fiber.

### Methods
#### new Fiber(function)
Creates a new fiber that executes function in a separate coroutine when the fiber is run. Does not immediately start running the fiber.
```dart
var fiber = new Fiber {
    // body
}
```
#### toString
The String representation of the fiber.

#### error
The error thrown by the fiber.
This will be null is the fiber hasn't been aborted. Otherwise it'll be an (subclass from) Exception.

#### isDone
Whether the fiber's main function has completed and the fiber can no longer be run. This returns false if the fiber is currently running or has yielded.

#### call(args...)
Start the fiber coroutine. The arguments given to ``call`` are the arguments for the fiber.

``call(arg)`` is special. This function is used to call a fiber with one argument, and to resume an fiber after it has been yielded (and let that yield return an argument).
#### run(args...)
Start the fiber coroutine. The arguments given to ``run`` are the arguments for the fiber.

``run(arg)`` is special. This function is used to run a fiber with one argument, or to resume an fiber after it has been yielded (and let that yield return an argument).

The difference between run and call is simple. run will replace the current fiber, call will be a child fiber.
```dart
var fiber = new Fiber {}
fiber.call()
IO.println("This code will be reached")
```
```dart
var fiber = new Fiber {}
fiber.run()
IO.println("This code will NOT be reached")
```
#### try(args...)
Start the fiber coroutine. The arguments given to ``try`` are the arguments for the fiber.

``try(arg)`` is special. This function is used to try a fiber with one argument, or to resume an fiber after it has been yielded (and let that yield return an argument).

If a fiber is aborted (throws an Exception) when the fiber was started by a try, the try will catch the error. Otherwise the error will keep aborting fibers.
	