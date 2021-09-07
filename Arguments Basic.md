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

In the following examples we will define a command that does the above.
Here's some boiler plate to get started
```py
import http.server
import socketserver
from arc import CLI

cli = CLI()


class Handler(http.server.SimpleHTTPRequestHandler):
    path = "index.html"


@cli.command()
def serve():
    """Command that serves basic HTML files"""
    port = 8080
    with socketserver.TCPServer(("", port), Handler) as httpd:
        print("Http Server Serving at port", port)
        httpd.serve_forever()


cli()
```
And save this html as `index.html`
```html
<!DOCTYPE html>
<html>
<head>
  <title>Serving with Arc</title>
</head>
<body>
  <h2>This file is getting served!</h2>
</body>
</html>
```
Now run the script with
```
$ python3 example.py serve
```
And go to [localhost:8080](http://localhost:8080) to confirm that the file is getting served. You should see "This file is getting served" in large text in the top left. You can kill the server with `Ctrl-c`. Now this example is perfectly functional, but we can extend it's usefullness by taking advantage of arguments!

# Positional Arguments
To start with, we'll add the ability to specify a file path to serve with a positional argument.
Positional arguments are declared by declaring a regular argument in Python. They are given values in the order declared, much like in python.
Add an argument named `file` to the serve function and set `Handler.path` to it's value
```py
@cli.command()
def serve(file):
    """Command that serves basic HTML files"""
    Handler.path = file
    port = 8080
    with socketserver.TCPServer(("", port), Handler) as httpd:
        print("Http Server Serving at port", port)
        httpd.serve_forever()

```
```
$ python3 example.py serve index.html
```
You should be able to open up [localhost:8080](http://localhost:8080) and again see the file is being served. To confirm that it's working, try renaming `index.html` and passing that new name in.

By default, positional arguments are always required, so if we try and execute the command without it:

```
$ python3 example.py serve
ERROR: No value provided for required positional argument: file
```
But it can be given a default value. For example:
```py
def serve(file="index.html"):
```
Would allow it to ommited on the command line
```
$ python3 example.py serve
```

## Variable Positional Arguments
There are some cases where you may want to pass in an arbitrary number of positional arguments to a function. In Python this is achieved through the `*args` construct. However, due to some implmentation details of arc, `*args` is not allowed. Instead, arc exports a `VarPositional` type that can be used to annotate an argument that those arguments need to go into.

We can use this type to allow for the `serve` command to serve an arbitrary number of files
```py
from arc import CLI, VarPositional
cli = CLI()

@cli.command()
def serve(names: VarPositional):
    '''Command that serves several files'''
    print(names)
    # implementation is left to the reader :)

cli()
```
```
$ python3 example.py serve index.html foo.html bar.html
['index.html', 'foo.html', 'bar.html']
```
Like in regular Python code, other positional arguments will be filled in first before the `VarPositional` argument is filled in.

`VarPositional` can be typed genercially, to give a type to what it will contain. The type will be resolved to:
```
VarPositional[T] -> list[T]
```


# Keyword Arguments
Keyword arguments are declared by declaring a [keyword-only argument](https://www.python.org/dev/peps/pep-3102/) for the function. This is done by adding a bare `*` argument to the argument list. So, add `port` to the argument list and remove it from inside the function.

```py
@cli.command()
def serve(file, *, port=8080):
    """Command that serves basic HTML files"""
    Handler.path = file
    with socketserver.TCPServer(("", port), Handler) as httpd:
        print("Http Server Serving at port", port)
        httpd.serve_forever()
```
It's value can be set via a keyword argument on the command line
```
$ python3 example.py serve --port 2020 index.html
```
Now you'll need to open [localhost:2020](http://localhost:2020) to see the document.

**Note**: While it is generally good practice to give keyword arguments a default value, it is not required. If not default value is provided, the argument will be required on the command line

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
Flags are similar to keyword arguments, but they do not accept a value. They represent a boolean value and as such, are declared in arc by annotating an argument with the `bool` type.
Let's add a `--validate` flag to validate the html passed to it.
```py
@cli.command()
def serve(file, *, port=8080, validate: bool):
    """Command that serves basic HTML files"""
    if validate and not file.endswith('.html'):
        raise ValueError(f"Provided file is not an html file!")

    Handler.path = file
    with socketserver.TCPServer(("", port), Handler) as httpd:
        print("Http Server Serving at port", port)
        httpd.serve_forever()
```
We can execute the command the same as we did before and the `validate` argument will be false
```
$ python3 example.py serve index.html
Hello, Sean!
```
Or we can execute it with the `--validate` flag validate the value!
```
$ python3 example.py greet --validate index.htm
ERROR: Provided file is not an html file
```
By default, the absence of a flag will be interpreted as a false value and it's presence as a true value. However, in certain cases, it may make sense to have the reverse behavior. This can be done easily in arc by declaring the argument with a default value of `True`. Then the presence of the flag on the command line with result in a false value being sent to the command.

And with that, we're done! With an function defintion as simple as
```py
def serve(file, *, port=8080, validate: bool):
```
You were able to represent some more complex ideas!

# Type Annotations
`bool` isn't the only type annotation that arc can take advantage of. Like mentioned above, `VarKeyword` and `VarPositional` can accept their contained type. Arc supports all basic builtin types, some standard lib types, and allows extension by adding your own types.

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
def serve(*, first_name="Joseph"):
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
