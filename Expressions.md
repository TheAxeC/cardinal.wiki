Thunderdog is heavily object oriented. So most expressions are syntactic sugar for method calls.

### Literals

Thunderdog has several literals. These create objects of the built-in type. The primitive [value][values] types have literal forms as do the built in collections: [lists][list] and [maps][map].

[values]: https://github.com/TheAxeC/ThunderDog-Script/tree/master/src
[map]: https://github.com/TheAxeC/ThunderDog-Script/tree/master/src
[list]: https://github.com/TheAxeC/ThunderDog-Script/tree/master/src

### Methods

```dart
IO.println("print this")
```

Every method call works as follows:
```dart
receiver.method(arguments)
```

Methods without arguments can be declared in one of 2 ways.
With or without parenthesis:
``` dart
someclass.method
someclass.method()
```

These two are not interchangable, they call different methods.

If the last or only argument to a method call is a function, it may be passed in as a block. (lambda)
``` dart
someClass.method(5, 10) {
   IO.println("An anonymous function")
   IO.println("someClass.method takes 3 arguments")
}
```

Thunderdog will first evaluate the receiver and arguments of a method call.
The receiver can be the result from some other method.

### Operators

In Thunderdog, operators are simply method calls:
``` dart
    5 + 3
```
Thunderdog calls the method `+(_)`, with argument `3`, on the receiver `5`.

There are three prefix operators:
``` dart
! ~ -
```
The others are infix operators:
``` dart
== != < > <= >= .. ... | & + - * / % >> << ^ []
```
Most of these operators probably look familiar. The .. and ... operators are "range" operators. 

Because the operators are handled as method calls, they can be overridden by a class. In other words, Thunderdog supports operator overloading.

#### Assignment operator 

The assignment operator is special. It can't be overloaded. 
The assignment operator is used to assign or store a value somewhere. The right-hand side can be any expression. The left hand side is either an identifier or a method call:
``` dart
someList[5] = 10
someClass.setter = 8
```
These method calls are setters, they invoke the method: `setter=(arg)`.
The behaviour of a setter can be regulated within a class, but the simple assignment can't be changed. 

#### Logical operator
The && ,|| and ?: operators can't be overloaded. They work like control flow structures. Depending on the operator and the left hand-side operator, the right-hand side may not be evaluated, **lazy evaluation** 

A && ("logical and") expression evaluates the left-hand argument. If it's false, it returns that value. Otherwise it evaluates and returns the right-hand argument.
``` dart
false && 1  // false
1 && 2      // 2
```
An || ("logical or") expression is reversed. If the left-hand argument is true, it's returned, otherwise the right-hand argument is evaluated and returned:
``` dart
false || 1  // 1
1 || 2      // 1
```

The ?: operator is also known are the "ternary" operator since it takes three arguments
``` dart
1 != 2 ? "math still works" : "okay, we broke math"
```
It takes a condition expression, followed by `?`, followed by a then expression, a `:`, then an else expression. Just like if, it evaluates the condition. If true, it evaluates (and returns) the then expression. Otherwise it does the else expression.

#### Subscript operator
The subscript operator []. It can be used as both a getter and a setter.
``` dart
list[5] // Invokes the getter
list[3] = 11 // Invokes the setter
```
The operator can also be defined to receive multiple arguments:
``` dart
matrix[3,5]
```
#### Overloadable operators 
The arithmetic operators: ``+ - * / %  ^ >> << == != < > <= >= .. ... | &``.
There standard usage is:
``` dart
+ for addition
- for negation (pre-fix, unary) or subtraction (in-fix, binary)
* for multiplication
/ for division
% for modulus
>> and << for right-side and left-side bit shifts
^ for power
==, >=, >, <, <=, != for a comparison test
| for the bitwise or operator
& for the bitwise and operator
.. and ... for ranges
```

All of them can be overloaded.

#### Other operators
The `is` keyword can be used for type checking.
The left hand side is an object, the right hand side is a class. The expression evaluates to true
if object is either an instance or subclass from the class.
``` dart 
5 is Num
```
#### Precedence

When you mix these all together, you need to worry about precedence—which operators bind more tightly than others—and associativity—how a series of the same operator is ordered. 

|PREC	|OPERATOR	|DESCRIPTION	|ASSOC|
|--------|---------------|---------------|-----|
|1	|`() [] .`	|Grouping, Subscript, Method call	|Left|
|2	|`- ! ~`	|Negate, Not, Complement	|Right|
|3	|`* / %`	|Multiply, Divide, Modulo	|Left|
|4	|`+ -`	|Add, Subtract	|Left|
|5	|`.. ...`	|Inclusive range, Exclusive range	|Left|
|6	|`<< >>`	|Left shift, Right shift	|Left|
|7	|`< <= > >=`	|Comparison	|Left|
|8	|`==`	|Equals	|Left|
|8	|`!=`	|Not equal	|Left|
|9	|`&`	|Bitwise and	|Left|
|10	|`^`	|Bitwise xor	|Left|
|11	|`|`	|Bitwise or	|Left|
|12	|`is`	|Type test	|Left|
|13	|`&&`	|Logical and	|Left|
|14	|`||`	|Logical or	|Left|
|15	|`?:`	|Conditional	|Right|
|16	|`=`	|Assign	|Right|
