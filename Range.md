## The ``Range`` class

This class extends [sequence][seq] and is iterable. They don't have their own dedicated literal syntax. Instead, the [number class][num] implements the .. and ... operators to create them:
```dart
1..8
```
This creates a range from one to eight, including eight itself. If you want a half-inclusive range, use ...:
```dart
2...5
```
This creates a range from two to five, not including five.

[num]:https://github.com/TheAxeC/ThunderDog-Script/wiki/Numbers
### Methods

#### from
Returns the ``from`` from the range.

#### to
Returns the ``to`` from the range.

#### min
Returns the minimum of ``to`` and ``from``. 

#### max
Returns the maximum of ``to`` and ``from``. 

#### isInclusive
Checks if the range is inclusive or not.

#### toString
The string representation of the value.

[seq]:https://github.com/TheAxeC/ThunderDog-Script/wiki/Sequence