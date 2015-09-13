## The ``Map`` and ``Table`` classes

A map is an associative collection. It holds a set of entries, each of which maps a key to a value. The same data structure has a variety of names in other languages: hash table, dictionary, association, table, etc.

You can create a map by placing a series of comma-separated entries inside curly braces. Each entry is a key and a value separated by a colon:
```dart
{
  "George": "Harrison",
  "John": "Lennon",
  "Paul": "McCartney",
  "Ringo": "Starr"
}
```
This creates a map that maps the first names of the Beatles to their last names. Syntactically, in a map literal, keys can be any literal, a variable name, or a parenthesized expression. Values can be any expression. Here, we're using string literals for both keys and values.

Semantically, values can be any object, and multiple keys may map to the same value.

### Methods
#### clear()
Removes all entries from the map.

#### containsKey(key)
Returns true if the map contains key or false otherwise.

#### count
The number of entries in the map.

#### keys
A Sequence that can be used to iterate over the keys in the map. Note that iteration order is undefined. All keys will be iterated over, but may be in any order, and may even change between invocations of Thunderdog.

#### remove(key)
Removes [key] and the value associated with it from the map. Returns the value.

If the key was not present, returns null.

#### values
A Sequence that can be used to iterate over the values in the map. Note that iteration order is undefined. All values will be iterated over, but may be in any order, and may even change between invocations of Thunderdog.

If multiple keys are associated with the same value, the value will appear multiple times in the sequence.

#### [key] operator
Gets the value associated with key in the map. If key is not present in the map, returns null.
```dart
var map = {"axel": " is cool", "psopv": "ide"}
IO.print(map["axel"]) // " is cool".
IO.print(map["matthijs"])  // "null".
```
#### [key]=(value) operator
Associates value with key in the map. If key was already in the map, this replaces the previous association.