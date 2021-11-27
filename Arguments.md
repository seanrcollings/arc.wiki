> In this document, 'parameter' is used to refer command-line parameters and 'argument' refers to the Python definition of the term

In arc, command-line parameters are defined using Python function arguments.

As an example, let's take the snippet from the README and allow it to accept someone's name from the command line to say hello to.
```py
from arc import CLI

cli = CLI()

@cli.command()
def hello(firstname, lastname=""):
    print(f"Hello, {firstname} {lastname}! Hope you have a wonderful day!")

cli()
```
In this snippet, we've declared a command `hello` with two positional parameters: `firstname` and `lastname`. Because `lastname` has a default of `""`, it is optional as input

To see how we can call this command, we can check the help documention for the `help` command
```
$ python example.py help hello
USAGE
  hello [--] <firstname> [lastname]
```
- `<firstname>`: Angle Brackets indicate that it's required
- `[lastname]`: Brackets indicate that it's optional

Now, with that knowledge, we can finally execute the command
```
# No Arguments
$ python example.py hello
No value provided for required argument firstname

# Just <firstname>
$ python example.py hello Joseph
Hello, Joseph ! Hope you have a wonderful day!

# Both Arguments
$ python example.py hello Joseph Joestar
Hello, Joseph Joestar! Hope you have a wonderful day!
```
And just like that, the command can recieve simple input!

## Argument types
arc uses argument type hints for data validation / conversion. For example, say we want to write a command that can sum two numbers together:
```py
from arc import CLI

cli = CLI()

@cli.command()
def add(val1: int, val2: int):
    print(f"The answer is: {val1 + val2}")

cli()
```
```
$ python example.py add 5 10
The answer is: 15
```
if the input fails to validate, arc will report a user-friendly error for the type
```
$ python example.py add 5 not-a-number
Invalid value for val2: not-a-number is not a valid integer
```

Some note about types:
- In Python, an argument without a type implictly has a type of `Any`. Because all of arc's input comes from the command line the implicit type is always `str`
- the `bool` type has special meaning in arc. Reference the [section on flags below](#flag-Parameter)

Reference [Argument Types](./Argument%20Types.md) for a comprehensive list of all supported types.

## Parameter metadata
Additional metadata can be declared about each argument using `Param()`

For example,
```py
from arc import CLI
from arc.types import Param

cli = CLI()

@cli.command()
def hello(
    firstname: str = Param(description="A person's first name"),
    lastname: str = Param(description="A person's last name", default="")
):
    print(f"Hello, {firstname} {lastname}! Hope you have a wonderful day!")

cli()
```

# Parameter Types
arc has three kinds of parameters. Each corresponds with different input syntax and different declaration syntax.

## Positional Parameter
Positional parameters are what you've been seeing in all the previous examples. Each value is matched in order from left to right to each parameter.

### Declaration
```py
from arc import CLI
from arc.types import Param

cli = CLI()

@cli.command()
def hello(firstname, lastname=""): # Both are positional parameters
    print(f"Hello, {firstname} {lastname}! Hope you have a wonderful day!")

cli()
```

### Usage
```
$ python example.py hello Joseph Joestar
Hello, Joseph Joestar! Hope you have a wonderful day!
```

### Notes
- For metadata, `PosParam()` is an explicit version of `Param()` for positional parameters. Metadata that isn't relevant for positional parameters is not allowed.

## Keyword Parameter
Keyword parameters (sometimes called switches, or options) are unordered parameters specified by name.

### Declaration
In [Python](https://www.python.org/dev/peps/pep-3102/), any argument that comes after a bare `*` is a keyword-only argument. arc uses the same semantics to declare keyword parameters.
```py
from arc import CLI
from arc.types import Param

cli = CLI()

@cli.command()
def hello(firstname, *, lastname=""):
    # firstname comes before the '*' and so is a positional parameter
    # lastname comes after the '*' and so is a keyword parameter
    print(f"Hello, {firstname} {lastname}! Hope you have a wonderful day!")

cli()
```

### Usage
```
$ python example.py hello Joseph --lastname Joestar
Hello, Joseph Joestar! Hope you have a wonderful day!
```
### Notes
- Just like positional parameters, a keyword parameter is optional if the argument is given a default value, and required otherwise. However, it is usually good practice to make most keyword parameters optional.
- For metadata, `KeyParam()` is an explicit version of `Param()` for keyword parameters. Metadata that isn't relevant for keyword parameters is not allowed. Additionally, by declaring `KeyParam()` metadata, the bare `*` is no longer required in the argument list (but is still allowed).

## Flag Parameter
Flags are similar to keywords parameters as they are referenced by name, but they can only represent a boolean value (True / False) and do not recieve an associated value.

### Declaration
Any argument declared with a `bool` type is a flag.
```py
from arc import CLI
from arc.types import Param

cli = CLI()

@cli.command()
def hello(firstname, reverse: bool):
    if reverse:
        firstname = firstname[::-1]

    print(f"Hello, {firstname}! Hope you have a wonderful day!")

cli()
```
### Usage
```py
$ python example.py hello Joseph
Hello, Joseph! Hope you have a wonderful day!

$ python example.py hello Joseph --reverse
Hello, hpesoJ! Hope you have a wonderful day!
```

### Notes
- Because flags can *only* represent two possible values, They are always optional. Absence of the flag implies False; presence of the flag implies True. That can be reversed by giving the argument a default of `True`.
- For metadata, `FlagParam()` is an explicit version of `Param()` for flag parameters. Metadata that isn't relevant for flag parameters is not allowed. Additionally, by declaring `FlagParam()` metadata, the `bool` type is no longer required (but is still allowed)



