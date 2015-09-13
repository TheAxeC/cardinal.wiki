Cardinal uses ".crd" as their file extension. These files are plain text files.
Cardinal will convert these files into bytecode which can be executed.

### Comments

Cardinal supports the '//' and the '/* code */' syntax for comments

``` dart
// This is a line comment

/*
 Comment over
 multiple lines
*/
```

### Newlines

Different statements are separated by newlines. Cardinal doesn't use semicolons.

### Identifiers and keywords

Identifiers in Cardinal may contain letters, numbers, underscores and the At-sign. They may not begin with a number and are case sensitive. Variables ending on an underscore are permitted, however Cardinal uses and creates hidden variables during it's compilation proces. These hidden variables always end on an underscore.

The keywords from Cardinal are listed below:
``` dart
break
class
construct
else
false
for
if
import
in
is
null
return
static
super
this
true
var
while
fields
field
pre
module
function
foreign
public
private
```

### Blocks

Curly braces are used to define blocks.
You can use them use them anywhere a statement is permitted. The bodies of functions and methods are also blocks. 

``` dart
{
    IO.println("This statement is within a block")
}
```

Cardinal supports special one-line blocks:

``` dart
{ "something that needs to be returned" }
```

This is the same as:
``` dart
{ 
return "something that needs to be returned" 
}
```

