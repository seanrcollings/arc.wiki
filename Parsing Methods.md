Arc provides several different Parsing Methods that change the way that input is interpreted.

# Keyword
Default parsing method. Assumes that input is in the form `argname=value.` Will throw an error if
given any positional arguments. Will except flags normally
## Examples

```py
from arc import CLI
from arc import ParsingMethod as pm
cli = CLI()

@cli.subcommand("greeting", pm.KEYWORD) # Since it is the default, specifying here is optional
def test(name="Jotaro Kujo"):
    print(f"Greeting, {name}!")

cli()
```
```out
$ python3 example.py greeting name="Sean"
Greeting, Sean!
```
Keyword commands also accept `**kwargs` as the final arguement. If it is any other argument, Arc will throw an error. Does not accept `*args`
```python
from arc import CLI
from arc import ParsingMethod as pm

cli = CLI()

@cli.subcommand("greeting", pm.KEYWORD)
def test(name="Jotaro Kujo", **kwargs):
    print(f"Greeting, {name}!")
    if len(kwargs) > 0:
        for key, val in kwargs.items():
            print(key, val)

cli()
```
```out
$ python3 example.py greeting name="Sean" age=19 occupation="Programmer"
Greeting, Sean!
age 19
occupation Programmer
```

# Standard
Assumes input in the form of `--name value --name2 value2` like a standard command line tool.
## Example
```python
from arc import CLI
from arc import ParsingMethod as pm

cli = CLI()

@cli.subcommand("greeting", pm.STANDARD)
def test(name="Jotaro Kujo"):
    print(f"Greeting, {name}!")

cli()
```
```out
$ python3 example.py greeting --name Sean Collings
Greeting, Sean Collings!
```

# Positional
Assumes input in the form of `value1 value2 value3`. Acts similarly to positional function arguments in Python and will be passed in the order recieved. Will throw an error if any keyword options are given.

## Example
```python
from arc import CLI
from arc import ParsingMethod as pm

cli = CLI()

@cli.subcommand("greeting", pm.POSITIONAL)
def test(name="Jotaro Kujo"):
    print(f"Greeting, {name}!")

cli()
```
```out
$ python3 example.py greeting Sean
Greeting, Sean!
```
Positional Scripts also accept `*args` as the final argument. If it is any other argument, Arc will throw an error. Does not accept `**kwargs`
```python
from arc import CLI
from arc import ParsingMethod as pm

cli = CLI()

@cli.subcommand("greeting", pm.POSITIONAL)
def test(name="Jotaro Kujo", *args):
    print(f"Greeting, {name}!")
    if len(args) > 0:
        for val in args:
            print(val)

cli()
```
```out
$ python3 example.py greeting "Sean" 19 "Programmer"
Greeting, Sean!
19
Programmer
```
# Raw
Raw commands won't do anything to the input and pass it to your function exactly as recieved. Essentially, it acts as just a wrapper around `sys.argv`. Primarily useful for when you want to take full control over how the input is interpreted for a specific command or namespace.
## Examples
```python
from arc import CLI
from arc import ParsingMethod as pm

cli = CLI()

@cli.subcommand("raw", pm.RAW)
def test(*args):
    print("Here the input!")
    print(*args)

cli()
```
```
$ python3 example.py raw option=val orphan --flag option="val with spaces"
Here's the input!
option=val orphan --flag option=val with spaces
```

# Parsing Method is inherited
Parsing Method can be specified on the CLI, namespace, or Command level.
```py x
from arc import CLI, namespace, ParsingMethod as pm

cli = CLI(parsing_method=pm.KEYWORD) # At CLI level

ns = namespace("namespace", parsing_method=pm.POSITIONAL) # at a namespace level

@ns.subcommand("greeting", pm.RAW)  # At Command level
def greeting(*args):
    print(args)
```
If the command type is not defined on the command, it inherits the type of it's parent.