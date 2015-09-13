## The ``Regex`` class

```dart
var regex = new Regex
regex.compile(regexExpr)
regex.getGroupCount()
regex.getGroup(nbr)
regex.search(str)
regex.match(str)
```

#### compile

This compiles a new regex expression.

#### getGroup and getGroupCount

Getgroup gets the number of groups that matched within the compiled regex.

getGroupCount searches for matched groups in a compiled expression. The parameter is the index of which subexpression needs to be retrieved. ``0`` indicates the complete expression, ``1-n`` indicate the capture groups

#### match

Checks if the given parameter, a string, can be matched to the regular expression.

#### search

Check if the regular expression can be matched to a substring from the given parameter, which is a string.