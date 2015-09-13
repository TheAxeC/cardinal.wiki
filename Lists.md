## The ``List`` class


A list is a compound object that holds a collection of elements identified by integer index. You can create a list by placing a sequence of comma-separated expressions inside square brackets:
```dart
["banana", "for", "scale", true]
```
Here, we've created a list of three elements. Notice that the elements don't have to be the same type.
This class extends [sequence][seq] and is iterable. 
[seq]:https://github.com/TheAxeC/ThunderDog-Script/wiki/Sequence

### Methods
#### add(item)
Appends item to the end of the list.

#### clear()
Removes all elements from the list.

#### count
The number of elements in the list.

#### insert(index, item)
Inserts item at the given index.

It is a runtime error if the index is not an integer or is out of bounds.

#### removeAt(index)
Removes the element at index. If index is negative, it counts backwards from the end of the list where -1 is the last element. All trailing elements are shifted up to fill in where the removed element was.
```dart
var list = ["a", "b", "c", "d"]
list.removeAt(1)
IO.print(list) // "[a, c, d]".
```
Returns the removed item.
```dart
IO.print(["a", "b", "c"].removeAt(1)) // "b".
```
It is a runtime error if the index is not an integer or is out of bounds.

#### [index] operator
Gets the element at index. If index is negative, it counts backwards from the end of the list where -1 is the last element.
```dart
var list = ["a", "b", "c"]
IO.print(list[1]) // "b".
```
It is a runtime error if the index is not an integer or is out of bounds.

#### [index]=(item) operator
Replaces the element at index with item. If index is negative, it counts backwards from the end of the list where -1 is the last element.
```dart
var list = ["a", "b", "c"]
list[1] = "new"
IO.print(list) // "[a, new, c]".
```
It is a runtime error if the index is not an integer or is out of bounds.

#### head
Returns the first element of the list.

#### tail
Returns a new list that is the same as the original list, except it doesn't include the first element.

#### last
Returns the last element of the list.

#### init
Returns a new list that is the same as the original list, except it doesn't include the last element.

#### conc(item)
Inserts item at the beginning of the list.

#### call()
This method assumes that the first element of the list is a function.
Than it will call that function use indices ``1 - arity of the function``.