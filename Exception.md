## The ``Exception`` class

The base class for all Exceptions. Users can create new Exceptions by inheriting from this class.

### Methods

#### new(message)
Creates a new Exception with the given message.

#### setMessage(message)
Set the message of the Exception to ``message``.

#### getMessage
Returns the message of the Exception.

#### toString
The string representation of the Exception.

#### getStackTrace
Is only valid after the Exception has been thrown.
Returns a string representation of the call-stack at the moment the exception was thrown.