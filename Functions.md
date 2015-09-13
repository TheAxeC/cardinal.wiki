## The ``Fn`` class

No self-respecting language today can get by without functions—first class little pieces of code. 
Functions are objects like everything else in Thunderdog, they are instances of the Fn class.

#### What are functions?
Most of the time you create a function just to pass it to some method. Taking a page from Ruby, a function is created by passing a block argument to a method. At its simplest, it looks like this:
```dart
receiver.someMethod {
  IO.println("This is the body!")
}
```
Here we're invoking the someMethod method on receiver. We're passing one argument, a function whose body is the following block—everything between that pair of curly braces.

Methods that take a block argument receive it as a normal parameter. someMethod could be defined like so:
```dart
class someClass {
  someMethod(fn) {
    // call fn and do other stuff
  }
}
```
A method can take other arguments in addition to the block. They appear before the block just like a regular argument list. For example:
```dart
receiver.someMethod("param1", 2) {
  IO.println("This is the body!")
}
```
Of course, you don't have to use a block argument to pass a function to a method. If you already have a function object, you can pass it like a regular argument:
```
var someFn = // Get a function...
receiver.someMethod(someFn)
```
#### Creation functions

Block arguments are purely sugar for creating a function and passing it in one little blob of syntax. There are some times when you want to create a function but don't need to pass it to a method. For that, you can call the Fn class's constructor:
```dart
var someFn = new Fn {
  IO.println("Hi!")
}
```
As you can see it takes a block argument too! You can however use a more generalized syntax:
```dart
function someFn {
  IO.println("Hi!")
}
```
These two definitions of someFn are exactly the same.

#### Function parameters
Of course, functions aren't very useful if you can't pass values to them. The functions that we've seen so far take no arguments. To change that, you can provide a parameter list surrounded by ``|`` immediately after the opening brace of the body, like so:
```dart
receiver.someMethod {|first, last|
  IO.println("first parameter: " + first)
  IO.println("second parameter: " + last)
}
```
Here we're passing a function to someMethod that takes two parameters, first and last. They are passed to the function when it's called:
```dart
class ClassOfReceiver {
  someMethod(fn) {
    fn.call(1, 2)
  }
}
```
It's an error to call a function with fewer arguments than its parameter list expects. If you pass too many arguments, the extras are ignored.

#### Returning values
The body of a function can return values. If no value is returned, it returns null implicitly.

```dart
new Fn {
    // returns null
}
```

```dart
new Fn {
    return "ok"
}
```
As seen in [Basic Syntax][syntax], blocks can have a special one-line form:
So the above function can be written as:
```dart
new Fn { "ok" }
```
#### Closures
Functions are closures, they can ccess variables defined outside of their scope. They will hold onto closed-over variables even after leaving the scope where the function is defined:
```dart
class Counter {
  static createClosure {
    var i = 0
    return new Fn { i = i + 1 }
  }
}
```
Here, the create method returns the function created on its second line. That function references a variable i declared outside of the function. Even after the function is returned from create, it is still able to read and assign to i:
```dart
var counter = Counter.createClosure
IO.println(counter.call()) // Prints "1".
IO.println(counter.call()) // Prints "2".
IO.println(counter.call()) // Prints "3".
```
### Methods
#### new Fn(function)
Creates a new function from... function. Of course, function is already a function, so this really just returns the argument. It exists mainly to let you create a "bare" function when you don't want to immediately pass it as a block argument to some other method.
```dart
var fn = new Fn {
  IO.print("The body")
}
```
It is a runtime error if function is not a function.

#### arity
The number of arguments the function requires.
```dart
IO.print(new Fn {}.arity)             // 0.
IO.print(new Fn {|a, b, c| a }.arity) // 3.
```
#### toString
The String representation of the function.

#### call(args...)
Executes the function with the given parameters.
The amount of parameters has to match the arity of the function.

[syntax]:https://github.com/TheAxeC/ThunderDog-Script/wiki/Basic-syntax