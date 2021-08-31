Arc uses Python function arguments syntax to define associated CLI arguments.
# Arguments - Basics
In Arc, there are 3 kinds of command line arguments
- Positional arguments
- Keyword arguments / Options
- Flags

The syntax for each argument type is as follows:
```
serve --port 8080 --validate -- file.html
      ^ keyword  |  ^flag    |  ^positional
```

In the following examples, we will define an argument of each of the above types. Let's build on our Hello world example from before, but allow it to greet the user, rather than the whole world, through arguments!

# Positional Arguments
Positional arguments are declared by declaring a regular argument in Python. They are given values in the order declared, much like in python.
Add an argument named `name` to the greet function.
```py
from arc import CLI
cli = CLI()

@cli.command()
def greet(name):
    '''Command that greets someone'''
    print(f"Hello, {name}!")

cli()
```
```
$ python3 example.py greet Sean
Hello, Sean!
```
This just created a positional argument! By default, positional arguments are always required, so if we try and execute the command without it:

```
$ python3 example.py greet
ERROR: No value provided for required positional argument: name
```
But it can be given a default value. For example:
```py
def greet(name="Joseph Joestar"):
```
Would allow it to ommited on the command line
```
$ python3 example.py greet
Hello, Joseph Joestar!
```

## Variable Positional Arguments
There are some cases where you may want to pass in an arbitrary number of positional arguments to a function. In Python this is achieved through the `*args` construct. However, due to some implmentation details of arc, `*args` is not allowed. Instead, arc exports a `VarPositional` type that can be used to annotate an argument that those arguments need to go into.

We can use this type to allow for the `greet` command to greet an arbitrary number of people
```py
from arc import CLI, VarPositional
cli = CLI()

@cli.command()
def greet(names: VarPositional):
    '''Command that greets several people'''
    print(f"Hello, {', '.join(names)}!")

cli()
```
```
$ python3 example.py greet Sean Jaren Brooke
Hello, Sean, Jaren, Brooke!
```
Like in regular Python code, other positional arguments will be filled in first before the `VarPositional` argument is filled in.

`VarPositional` can be typed genercially, to give a type to what it will contain. The type will be resolved to:
```
VarPositional[T] -> list[T]
```


# Keyword Arguments
Keyword arguments are declared by declaring a [keyword-only argument](https://www.python.org/dev/peps/pep-3102/) for the function. This is done by adding a bare `*` argument to the function. For example, we can make the name argument from the previous example keyword.

```py
def greet(*, name="Joseph Joestar"):
```
It's value is now set via a keyword argument on the command line
```
$ python3 example.py greet --name Sean
Hello, Sean!
```

## Variable Keyword Args
Similar to `*args`, arc does not allow `**kargs` and instead exports a
`VarKeyword` type to annotate the desired argument with.

```py
from arc import CLI, VarKeyword

cli = CLI()

@cli.command()
def greet(kwargs: VarKeyword):
    """Command that greets someone"""
    print(kwargs)


cli()
```
```
$ python example.py greet --first-name Sean --last-name Collings
{'first-name': 'Sean', 'last-name': 'Collings'}
```
**Note** because the type is all that really matters in this case, `VarKeyword` types are not required to come after `*`

`VarKeyword` can also be typed generically, resolving the type to:
```
VarKeyword[T] -> dict[str, T]
```

# Flags
Flags are similar to keyword arguments, but they do not accept a value. They represent a boolean value and as such, are declared in arc by annotating an argument with the `bool` type. Let's add the ability to reverse the name of someone we're greeting with a `--reverse` flag.
```py
from arc import CLI
cli = CLI()

@cli.command()
def greet(*, name="Joseph Joestar", reverse: bool):
    '''Command that greets someone'''
    if reverse:
        name = name[::-1]

    print(f"Hello, {name}!")

cli()
```
We can execute the command the same as we did before and the `reverse` argument will be false
```
$ python3 example.py greet --name Sean
Hello, Sean!
```
Or we can execute it with the `--reverse` flag to reverse the name!
```
$ python3 example.py greet --name Sean --reverse
Hello, naeS!
```
By default, the absence of a flag will be interpreted as a false value and it's presence as a true value. However, in certain cases, it may make sense to have the reverse behavior. This can be done easily in arc by declaring the argument with a default value of `True`. Then the presence of the flag on the command line with result in a false value being sent to the command

# Type Annotations
`bool` isn't the only type annotation that arc can take advantage of. Arc supports all builtin types, some standard lib types, and allows extension by adding your own types.

For example, let's write a simple command that will take in two numbers, sum them, then return them.

```py
from arc import CLI
cli = CLI()

# We define both arguments as integers,
# so arc will insure that both of them
# are integers before passing them off to the command
@cli.command()
def sum(val1: int, val2: int):
    '''Sums two values'''
    print(f"The sum is: {val1 + val2}")

cli()
```
```
$ python3 example.py sum 1 3
The sum is: 4
```
If an invalid value is entered on the command line for an argument, arc will error.
```
$ python3 example.py sum 1 not-a-number
ERROR: Argument val2 expected a whole number integer, but was not-a-number.
```
This way you can gurantee that your command always recieves good data!

Refer to [supported data types](./Data-Types.md) for more information on types.


# Kebab Case
By default, any arguments that contains underscores will be converted to `kebab-case` for the command line. For example:

```py
from arc import CLI

cli = CLI()

@cli.command()
def greet(*, first_name="Joseph"):
    """Command that greets someone"""
    print(f"Hello, {first_name}!")

cli()
```

```
$ python3 example.py --first-name Sean
Hello, Sean!
```
This behavior can be disabled by toggling `config.transform_snake_case` to `False`.

# Advanced usage
Please refer to [advanced usage](./Arguments%20Advanced.md) for further details
