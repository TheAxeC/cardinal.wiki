## The ``String`` class

A string is an array of bytes. This class extends [sequence][seq] and is iterable.
String literals are surrounded in double quotes:
```dart
"hello world"
```
A handful of escape characters are supported:
```dart
"\0" // The NUL byte: 0.
"\"" // A double quote character.
"\\" // A backslash.
"\a" // Alarm beep. (Who uses this?)
"\b" // Backspace.
"\f" // Formfeed.
"\n" // Newline.
"\r" // Carriage return.
"\t" // Tab.
"\v" // Vertical tab.
```
A \u followed by four hex digits can be used to specify a Unicode code point:
```dart
IO.print("\u0041\u0b83\u00DE") // "AஃÞ"
```
A \x followed by two hex digits specifies a single unencoded byte:
```dart
IO.print("\x48\x69\x2e") // "Hi."
```
Strings are immutable chunks of text. More formally, a string is a sequence of Unicode code points encoded in UTF-8.

If you never work with any characters outside of the ASCII range, you can treat strings like a directly indexable array of characters.

In UTF-8, a single Unicode code point may be encoded as one or more bytes. This means you can't directly index by code point. There's no way to jump directly to, say, the fifth code unit in a string without walking the string from the beginning and counting them as you go.

Because counting code units is relatively slow, string methods generally index by byte, not code unit. When you do:
```dart
someString[3]
```
That means "get the code unit starting at byte three", not "get the third code unit in the string". This sounds scary, but keep in mind that the methods on string return byte indices too. So, for example, this does what you want:
```dart
var str = "somëstring"
var sPosition = str.indexOf("s")
IO.print(str[sPosition]) // "s"
```
In general, methods on strings work in terms of code units if they can do so efficiently, and otherwise deal in bytes.
[seq]:https://github.com/TheAxeC/ThunderDog-Script/wiki/Sequence
### Static Methods
#### String.fromCodePoint(codePoint)
Creates a new string containing the UTF-8 encoding of codePoint.
It is a runtime error if codePoint is not an integer between 0 and 0x10ffff, inclusive.

#### Methods
#### byteAt(index)

Gets the value of the byte at byte offset index in the string.
```dart
IO.print("hello".byteAt(1)) // 101, for "e".
```
If the index is negative, it counts backwards from the end of the string.
It is a runtime error if index is not an integer or is out of bounds.

#### bytes
Gets a Sequence that can be used to access the raw bytes of the string and ignore any UTF-8 encoding. In addition to the normal sequence methods, the returned object also has a subscript operator that can be used to directly index bytes.

#### codePointAt(index)
Gets the value of the UTF-8 encoded code point starting at byte offset index in the string. Unlike the subscript operator, this returns the code point as a number.

If the byte at index does not begin a valid UTF-8 sequence, or the end of the string is reached before the sequence is complete, returns -1.

#### contains(other)
Checks if other is a substring of the string.

It is a runtime error if other is not a string.

#### count
Returns the length of the string.

#### endsWith(suffix)
Checks if the string ends with suffix.

It is a runtime error if suffix is not a string.

#### indexOf(search)
Returns the index of the first byte matching search in the string or -1 if search was not found.

It is a runtime error if search is not a string.

#### startsWith(prefix)
Checks if the string starts with prefix.

It is a runtime error if prefix is not a string.

#### +(other) operator
Returns a new string that concatenates this string and other.

It is a runtime error if other is not a string.

#### ==(other) operator
Checks if the string is equal to other.

#### !=(other) operator
Check if the string is not equal to other.

#### [index] operator
Returns a string containing the code unit starting at byte index.

If index points into the middle of a UTF-8 sequence, this returns an empty string:

It is a runtime error if index is greater than the number of bytes in the string.