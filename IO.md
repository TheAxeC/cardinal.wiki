## The ``IO`` class

```dart
IO.print(param)
IO.println(param)
IO.write(obj)
IO.read(prompt)
IO.read
IO.clock
IO.time
```

#### Printing

``print(param)`` print the given parameters (up to 16) to the output device of the VM. All parameters will be concatenated. 

``println(param)`` print the given parameters (up to 16) to the output device of the VM. All parameters will be concatenated and prints a newline at the end.
It can also be called without parenthesis to just print a newline. 

``write(obj)`` will print the object to the output device of the VM.

#### Read

``read`` will read input from the console.

``read(prompt)`` will first print the prompt and then read input from the console.

#### Time

``time`` returns the current time.

``clock`` returns the current time.