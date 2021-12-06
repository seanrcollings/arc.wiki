Every arc application comes packed with a builin `help` command.

## Basic Example
```py
from arc import CLI

cli = CLI()


@cli.command("hello")
def hello(name: str):
    """Friendly greet someone"""
    print(f"Hello, {name}!")


cli()
```
### General Help information
```
$ python example.py --help
USAGE
    cli <command> [arguments ...]

DESCRIPTION
    View specific help with "help <command-name>"

ARGUMENTS
    --help (-h)     display this help
    --version (-v)  display application version

SUBCOMMANDS
    help            Displays information for a given command
    hello           Friendly greet someone
```
### Specific command information
```
$ python example.py  help hello
USAGE
    cli hello <name>

DESCRIPTION
    Friendly greet someone

ARGUMENTS
    <name>
```

## Docstring Parsing
As you saw above, arc parses the function's docstring and uses it as part of the documentation it generates. The start of the docstring will be used as the description for the command, and you can define additional sections by defining a section heading (`# <Section Name>`). For instance:
```py
from arc import CLI

cli = CLI()


@cli.command("hello")
def hello(name: str):
    """Friendly greet someone

    # Examples
    \b
    > hello Sean
    Hello, Sean!
    > hello 'Joeseph Joestar'
    Hello, Joseph Joestar!
    """
    print(f"Hello, {name}!")


cli()
```
Will prodce this output:
```
$ python example.py help hello
USAGE
    cli hello <name>

DESCRIPTION
    Friendly greet someone

ARGUMENTS
    <name>

EXAMPLES
    > hello Sean
    Hello, Sean!
    > hello 'Joeseph Joestar'
    Hello, Joseph Joestar!
```

### Some Notes:
- arc will preseve paragraphs (i.e two subsequent newlines), but does not gurantee that a single line-break will be preseved. To ensure that the newlines are correct, you can add `\b` to the start of a block to indicate to arc that it is already formatted properly.
- Some documentation can be declared in the docstring along with other locations. Please note that the docstring will *always* have lower priority than the other locations.
- An `Arguments` sections is treated differently than other sections (refer to section below)


## Argument Descriptions
Command paramaters can be described in the documentation in two ways: Param metadata and in the function docstring.

### Param Metadata
Adding `description` to `Param()` will add it to the documentation as well
```py
from arc import CLI
from arc.types import Param

cli = CLI()


@cli.command("hello")
def hello(name: str = Param(description="Person to say hello to")):
    """Friendly greet someone"""
    print(f"Hello, {name}!")


cli()
```
```
$ python example.py help hello
USAGE
    cli hello <name>

DESCRIPTION
    Friendly greet someone

ARGUMENTS
    <name>  Person to say hello to
```

### Arguments Section
With the same effect as above, it can be added in a `Arguments` section of the function docstring
```py
from arc import CLI
from arc.types import Param

cli = CLI()


@cli.command("hello")
def hello(name: str):
    """Friendly greet someone

    # Arguments
    name: Person to say hello to
    """
    print(f"Hello, {name}!")


cli()
```
This will produce identical output to above. Note that if both are present the metadata takes priority.

