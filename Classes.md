## The ``Class`` class

Every value is an object, and every object is an instance of a class. Even numbers, booleans and null are full-featured objects—instances of their respective classes.

Classes contain both behaviour and state. Behaviour is defined in methods which are stored in the class. State is defined in fields, whose values are stored in each instance.

### Defining a class
Classes are created using the class keyword, what a suprise:
```dart
class Student {}
```
This creates a class named Student with no methods or fields.

You can also use anonymous classes:
```dart
var someVariable
someVariable = class {}
```

#### Defining methods
To let the Student do anything, we need to give it methods.
```dart
class Student {
    study() {
        IO.println("Totally studying right now.")
    }
}
```
This defines a study method that takes no arguments. To support parameters, add a parenthesized parameter list after the method's name:
```dart
class Student {
    study(course) {
        IO.println("Studying for " + course)
    }
}
```

Methods can be called as soon as a class is created:
```dart
(class {
    static method {
        IO.println("Alright")
    }
}).method

(new class {
    method {
        IO.println("Alright")
    }
}).method
```
This is only possible for anonymous classes.
#### Signature
Unlike most other dynamically-typed languages, in Cardinal you can have multiple methods in a class with the same name, as long as they have a different parameter signature. In technical terms, you can overload by arity. So this class is fine:
```dart
class Unicorn {
    study() {
        IO.println("Totally studying right now.")
    }

    study(course) {
        IO.println("Studying for " + course)
    }
}
```
The number of arguments provided at the callsite determines which method is chosen.

It's often natural to have the same conceptual operation work with different sets of arguments. In other languages, you'd define a single method for the operation and have to check for "undefined" or missing arguments. Cardinal just treats them as different methods that you can implement separately.

Signature is a bit more than just arity. It also lets you distinguish between a method that takes an empty argument list (()) and no argument list at all:
```dart
class WhatIsGoingOn {
  method { "no argument list" }
  method() { "empty argument list" }
}
```
Like the example shows, having two methods that differ just by an empty set of parentheses is pretty confusing. That's not what this is for. It's mainly so you can define methods that don't take any arguments but look "method-like". 

Methods that don't need arguments and don't modify the underlying object tend to omit the parentheses. These are "getters" and usually access a property of an object, or produce a new object from it:
```dart
(1..3).min
```
Other methods do change the object, and it's helpful to draw attention to that:
```dart
list.clear()
```

#### Operators
Operators are just special syntax for a method call on the left hand operand (or only operand in the case of unary operators like !). In other words, you can think of a + b as meaning a.+(b).

You can define operators in your class like so:
```dart
class Student {
    // Infix:
    +(knowledge) {
        IO.println("Student got smarter, it is super effective")
    }

    // Prefix:
    ! {
        IO.print("What could this do?")
    }
}
This can be used to define any of these operators:
```dart
// Infix:
+  -  *  /  %  <  >  <=  >=  ==  !=  &  | << >> ^ .. ...

// Prefix:
!  ~  -
```

Note that ``-`` can be both a prefix and infix operator. If there's a parameter list, it's the infix one, otherwise, it's prefix. Since Cardinal supports overloading by arity, it's no problem for a class to define both.

#### Fields
All state stored in instances is stored inside of fields. The name of a field follows the same rules as the identifiers: they may contain letters, numbers, underscores and the At-sign. They may not begin with a number and are case sensitive. Fields are declared within a fields tag or declared using the field tag:
```dart
class Rectangle {
    fields {
        _width
        _height
    }

    public field _fieldName

    area { _width * _height }

    // Other stuff...
}
```
Here, _width and _height in the area getter refer to fields on the rectangle instance. You can think of them like this.width and this.height in other languages.

When a field name appears, Cardinal looks for the nearest enclosing class and looks up the field on the instance of that class. Field names cannot be used outside of an instance method. They can be used inside a function in a method. Cardinal will look outside any nested functions until it finds an enclosing method.

Unlike variables, fields are implicitly declared by simply assigning to them. If you access a field before it has been initialized, its value is null.

Using the "public" keyword, a setter and getter will be automatically generated.

#### Setters
Cardinal supports setters:
```dart
class Student {
    fields {
       studies
    }

    studies=(bool) { studies = bool }
    
    studies { studies }
}

var c = new Student
c.studies = true
IO.println(c.studies)
```

By appending a ``=`` after the methodName, but before the parenthesis, the method becomes a setter.
It can then be used as a left-hand side value. 

Setters are only allowed to have one parameter.

#### Subscript operators
The subscript operator can also be overloaded, as both a getter and as a setter.
The subscript operator can be defined for multiple arguments. The following is valid.
```dart
class Student
    [a, b] {
        IO.println(a, b)	
    }
	
    [b] {
        IO.println(b)	
    }
}

var s = new Student
s["first", "second"]
s["first"]
```

The setter variant of the subscript operator can be defined by using the rules for setters: append a ``=`` to the end of the name:
```dart
class Student
    [a, b]=(other) {
        IO.println(a, b)	
    }
	
    [b]=(other) {
        IO.println(b)	
    }
}
```

#### Constructors
To create a new instance of a class, you use the new keyword. By default, both the ``new`` and the ``new()`` constructors are defined. We can make a Student like so:
```dart
new Student
new Student()
```

You almost always want to define some state or do some other initialization on a new object. For that, you'll want to define a constructor, like so:
```dart
class Student {
    new {
        IO.print("I am a constructor!")
    }
}
```
When you create an instance with new, its constructor will be invoked. It's just a method with a special name. Like methods, you can pass arguments to the constructor by adding a parenthesized parameter list after new:
```dart
class Student {
    new(name, university) {
        IO.print("My name is " + name + " and I study at " + university + ".")
    }
}
```
Values are passed to the constructor like so:
```dart
new Student("Axel", "UHasselt")
```
Like other methods, you can overload constructors by arity.

#### Encapsulation
All fields are private in Cardinal. Object's fields can only be directly accessed from within methods defined on the object's class. You cannot even access fields on another instance of your own class, unlike C++ and Java. This creates full encapsulation

If you want to make a property of an object visible, you need to define a getter to expose it:
```dart
class Rectangle {
  width { _width }
  height { _height }

  // ...
}
```
To allow outside code to modify the field, you'll also need to provide setters:
```dart
class Rectangle {
  width=(value) { _width = value }
  height=(value) { _height = value }
}
```
There is no such thing as visibility keywords in Cardinal. All fields are private and all methods are public. 

#### Metaclasses
A is a class that inherits from base class ``Class``. It contains the static methods from A, aswell as the instance methods from Class.
```dart
class A {}
(new A)
```

#### Static Methods
```dart
class A {
    static method {

    }
}
A.method // is Valid
(new A).method // is invalid
```

static methods are methods that have the ``static`` keyword before them. They can only be called on the Class, not on the instances. 

##### The ``pre`` method
The purpose of the ``pre`` tag is to initialise static data from a class.
The ``pre`` method is a static method, that will be implicitly defined if the user doesn't implement one.

It will execute when the class is created.
```dart
class A {
    pre {
        IO.println("class A is just created")
    }
}
```

The ``pre`` method can also receive arguments:
```dart
class A {
    pre(b) {
	IO.println("OK", b)
    }
}("String")
```

#### Static fields
They work similar to fields except the data is stored on the class itself, and not the instance. They can be used in both instance and static methods.
```dart
class Foo {
    fields {
        static __a
    }

    static field _b

    // Set the static field in a static method
    static set(a) {
        __a = a
    }

    setFromInstance(a) {
        __a = a
    }

    // Can use __a in both static methods...
    static bar { __a }

    // ...and instance ones.
    baz { __a }
}
```
Just like instance fields, static fields are initially null. However, they can be initialised within a ``pre`` method.

#### Inheritance
A class can inherit from a "parent" or superclass. In fact, Cardinal allows multiple inheritance. When you invoke a method on an object of some class, if it can't be found, it walks up the chain of superclasses looking for it there. 

Multiple inheritance might be dangerous. However Cardinal deals with them quite effectively. The "extends and implements" model from Java is one way to deal with multiple inheritance. But due to the dynamic behaviour of Cardinal, I thought it would be nice to have multiple inheritance.

By default, any new class inherits from Object, which is the superclass from which all other classes ultimately descend. You can specify a different parent class using is when you declare the class:
```dart
class CSStudent is Student {}
```
This declares a new class CSStudent that inherits from Student.

Note that you should not create classes that inherit from the built-in types (Bool, Num, String, Range, List). The built-in types expect their internal bit representation to be very specific and get horribly confused when you invoke one of the inherited built-in methods on the derived type.

The metaclass hierarchy does not parallel the regular class hierarchy. So, if CSStudent inherits from Student, CSStudent's metaclass will not inherit from Students's metaclass. In more simplistic terms, this means that static methods are not inherited.

Constructors, however, initialize the instance after it has been created. They are defined as instance methods on the class and not on the metaclass. That means that constructors are inherited.

##### Diamond problem
Now, how do we deal with the diamond problem:
```dart
class A {}
class B is A {}
class C is A {}
class D is B,C {}
```
Cardinal solves this by it's copy down inheritance. When B is created, all methods from A are copied into B. When C is created, all methods from A are copied into B.  When we create D, all methods from C are copied into D, then all methods from B are copied into D. After this, all methods from D are bound. So methods that have the same signature, or methods that are inherited from the same class, just override one another. 

```dart
class A {
	meth { IO.println("A") }
}
class B  {
	meth { IO.println("B") }
}
class C {
	meth { IO.println("C") }
}
class D is B, C, A {}

(new D).meth
```
The overriding happens from right to left.
The above example print out: ``B``. 

#### Method parsing rules
Because Cardinal is dynamic and doesn't limit how you should name things, conflicts can happen.
```dart
class Student {
    fields {
       studies
    }

    studies=(bool) { studies = bool }
    
    studies { studies }
}
```
In this example, we want the getter ``studies`` to return the field ``studies``, and that is what will happen. But how does the compiler decide this.

When the compiler finds a name and has to decide what that name means, it goes through the next rules:
 1. Check if the name is a static field (up to this point)
 2. Check if the name is a local variable (up to this point)
 3. Check if the name is a declared field (up to this point)
 4. If it's a lowercase name, treat is as a method
 5. Otherwise, treat it like a global variable

What effect do these rules have:
In the next example, inside method:
``a`` will be seen as a method.
It is not a static field, nor a local variable, nor a (yet) declared field.
```dart
class A {
    method {
        IO.println(a)	
    }
	
    fields {
	a
    }
}
```

Another side effect is that you can only use global variables that start with an uppercase letter inside methods.

### Dynamic class

```dart
class A {
    
}

class A {
    // Adds methods to the original class A
    // If there are fields within this declaration, a new class A will be created
}

### Methods
#### name
The name of the class.

#### bindMethod(fn, name)
Binds ``fn`` as an instance method with the given name to the class.

#### bindMethodStatic(fn, name)
Binds ``fn`` as a static method with the given name to the class.

#### tradeStaticMethod(cls, name)
Binds the method with the given name from the given class, to this class as a static method.

#### tradeMethod(cls, name)
Binds the method with the given name from the given class, to this class as an instance method.
