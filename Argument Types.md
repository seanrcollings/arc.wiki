When Possible, arc uses builtin and standard library data types for arguments. But if no type is available, or the builtin types don't provide the neccessary functionality, arc may implement a custom type.

All examples in this document should run as-is

# Standard Libary Types
### `string`
This is considered the default type is no type is specified. `str(v)` is used which, in most cases, will be comparable to no change
### `int`
arc uses `int(v)` to convert the value. Note that decimal input (`1.4`) will result in an error, not a narrowing operation.
### `float`
Likewise, arc uses `float(v)`
### `bool`
Since booleans have special meaning in arc (they imply a flag argument), the boolean ParamType will rarely be used. However, it should be noted that it will handle the following input:
- numbers: 0: False | >= 1 : True
- strings: `'true'`, `'false'`, `'t`',` 'f'`
### `bytes`
Converted using `v.encode()`
### `list`
Allows a list of comma-delimited elements as input
```py
from arc import CLI
cli = CLI()

@cli.subcommand()
def list_type(numbers: list):
    print(type(number))
    print(numbers)

cli()
```
```
$ python3 example.py list-type 1,2,3
<class 'list'>
["1", "2", "3"]
```
>Collection Types can also be typed generically, which enables data conversion on each of their elements. Replace `list` with `list[int]` in the example above and then each item will be a integer, rather than a string. This works for `set` and `tuple` as well. If no sub-type is provided, `str` is assumed

### `set`
Similar to `list`, but will filter out any non-unique elements.
### `tuple`
Similar to `list`, but immutable.

In conformance with PEP 484: when generically typed, `tuple[int, int]` enforces a size-2 tuple where both elements are an integer; `tuple[int, ...]` enforces that the element's type is integer, but may be arbitrarily sized.


### `typing.Union`
Allows the input to be multiple different types.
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
$ python3 example.py union-type 5
<class 'int'>

$ python3 example.py union-type somestring
<class 'str'>
```
arc will attempt to coerce the input into each type, from left to right. The first to succeed will be passed along to the command.

### `typing.Literal`
Enforces that the input must be a specific sub-set of values
```py
from typing import Literal
from arc import CLI
cli = CLI()

@cli.subcommand()
def literal_type(word: Literal['foo', 'bar', 'baz']):
    print(value)

cli()
```
```
$ python example.py literal-type foo
foo
```
```
$ python example.py literal-type other
Invalid value for value: ainfeianf must be foo, bar or baz
```

### `pathlib.Path`
Path won't perform any validation checks to assert that the input is a valid path, but it just offers the convenience of working with path objects rather than strings. Check the `ValidPath` custom type for additional validations
### `enum.Enum`
Similar to `typing.Literal`, restricts the input to a specific sub-set of values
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

# Arc Types
Arc provides a variety of additional types:

### `VarPositional`
Because of some implementation details, arc does not support variardic `*args`. `VarPostional` acts as the equivelant type in arc.
```py
from arc import CLI
from arc.types import VarPositional
cli = CLI()

@cli.subcommand()
def var(words: VarPositional):
    print(words)

cli()
```
```
$ python example.py var foo bar baz boo bill
["foo", "bar", "baz", "boo", "bill"]
```
`VarPositional` is a collection type and so can be typed generically: `VarPositional[int]`

### `VarKeyword`
Similar to above, arc does not support var-keyword `**kwargs`. `VarKeyword` acts as *its* equivelant.
```py
from arc import CLI
from arc.types import VarKeyword
cli = CLI()

@cli.subcommand()
def key(stats: VarKeyword):
    print(stats)

cli()
```
```
$ python manage.py key --name Sean --age 20 --height 5,11
{'name': 'Sean', 'age': '20', 'height': '5,11'}
```
`VarKeyword` can be typed generically to enforce a type of all the values, but not the keys as they must be all strings.

### `Context`
Reference [Context](./Context.md) for details

### `File`

### `Range`



