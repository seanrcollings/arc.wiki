Here are are all the types that arc supports by default

# Builtins
Arc supports type conversion to these builtin types:
- `int`
- `float`
- `bool`
- `bytes`
- `list`
- `set`
- `tuple`

## Examples
### Int Conversion
```py
from arc import CLI

cli = CLI()

@cli.subcommand()
def number_type(number: int):
    '''Prints the type of a number'''
    print(type(number))

cli()
```

```
$ python3 example.py number-type 5
<class 'int'>
```

### Float Converion
```py
from arc import CLI
cli = CLI()

@cli.subcommand()
def float_type(number: float):
    '''Prints the type of a float'''
    print(type(number))

cli()
```

```
$ python3 example.py float-type 5.3
<class 'float'>
```

### List conversion
```py
from arc import CLI
cli = CLI()

@cli.subcommand()
def list_type(numbers: list):
    '''Prints the type of a float'''
    print(type(number))
    print(numbers)

cli()
```

```
$ python3 example.py list-type 1,2,3
<class 'list'>
["1", "2", "3"]
```
Collection Types can also be typed generically, to enable each element to be converted. Replace `list` with `list[int]` in the example above and then each item will be a integer, rather than a string. This works for `set` and `tuple` as well.


# Standard Lib Types
Arc supports the following standard lib types
- `typing.Union`
- `typing.Literal`
- `typing.Any`
- `pathlib.Path`
- `enum.Enum`
- Possibly more in the future?

## Union Type
The union type is used to specify that an argument has two or more possible types.
```py
from typing import Union
from arc import CLI
cli = CLI()

@cli.subcommand()
def union_type(number: Union[int, str]):
    print(type(number))

cli()
```

```
$ python3 example.py union-type 5.3
<class 'int'>

$ python3 example.py union-type somestring
<class 'str'>
```
Arc will attempt to convert to each type within the union, from left to right, and the first one to succeed will be passed to the command. If none succeed, an error will be raised.

## Path Type
The Path conversion doesn't perform any validation, but it just offers the convenience of working with path objects rather than strings.
```py
from pathlib import Path
from arc import CLI

cli = CLI()

@cli.command()
def path_type(path: Path):
    print(path.as_posix())

cli()
```


## Enum Type
You can use the Python standard library Enum to define a specific subset of acceptable values to an argument.
```py
from enum import Enum
from arc import CLI

cli = CLI()

class Color(Enum):
    RED = "red"
    YELLOW = "yellow"
    GREEN = "green"

@cli.command()
def paint(color: Color):
    if color == Color.RED:
        print("You painted the walls the bloodiest of reds")
    elif color == Color.YELLOW:
        print("You painted the walls the most fabulous yellow")
    else:
        print("You painted the walls the deepest of greens")

cli()
```
Since red is a defined value on the `Color` enumeration, it is a valid argument value
```
$ python3 example.py paint red
You painted the walls the bloodiest of reds
```
Any other value will be considered invalid
```
$ python3 example.py paint blue
ERROR: Argument color must be one of: red, yellow, or green, but was blue.
```


## Literal Type
The literal type can also be used to define a limited subset of values that are acceptable.

```py
from typing import Literal
from arc import CLI

cli = CLI()

@cli.command()
def pick_pain(color: Literal["red", "green", "blue", "yellow"]):
    print(f"You picked {color}")

cli()
```