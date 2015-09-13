Thunderdog doesnt support the nice try-catch syntax, but it does come with Exception Handling.
There are several types of errors possible.

### Syntax errors

The first errors you're likely to run into are syntax errors. These include simple bugs where your code doesn't follow the language's grammar, like:
```
1 / * + 2 
```
Thunderdog will detect these errors and generate an error at compile time.
In this case the error would be:
``` dart
  error: [main line 1] Error at '*': Expected expression.
```
Other more semantic errors, such as trying to use an non-existing variable, or declaring two variables with the same name in the same scope, are also caught by the compiler.

### Runtime errors

Most runtime errors come from the VM itself.
They arise from code trying to perform an operation that the VM can't do. The most common error is a "method not found" one. If you call a method on an object and its class (and all of its superclasses) don't define that method, than a runtime error will be thrown.

Then it stops executing code. A runtime error implies there's a bug in your code and it wants to draw your attention to it. To help you out, it prints a stack trace showing where in the code the error occurred, and all of the method calls that led to it.

### Handling runtime errors

Most of the time, runtime errors indicate a bug in your code and the best solution is to fix the bug. However, sometimes it's useful to be able to handle them at runtime.

When a runtime error occurs, the current fiber is aborted. Normally, Thunderdog will also abort any fibers that invoked that one, all the way to the main fiber, and then exit the VM.

However you can catch the thrown exception by using a try. This try method will then capture the exception and return it as an exception object. The called fiber can no longer be used, but any other fibers can proceed as usual. 

You can abort a fiber by either of the following methods:
``` dart
Fiber.abort("error string") // will create a generic Exception failure
Fiber.throw(someExceptionClass) // will throw the "someExceptionClass" 
```

### Exception class

The Exception class is used for exception handling.
``` dart
var exep = new Exception("error") // The empty constructor is also defined by default
exep.getStackTrace
exep.getMessage
exep.setMessage("another error")
```

### Failure

Should a try be too heavy for a certain situation, you can use the Exception class or null value as a regular return value. This way, no real error will be thrown or created, yet you can still enjoy the advantages of handling a failure during for example the parsing of a file.