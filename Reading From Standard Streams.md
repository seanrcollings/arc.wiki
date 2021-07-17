A command can recieve the contents of STDIN or STDERR by using the `stdin` and `stderr` callbacks.

# Example
```py
from arc import CLI, callbacks

cli = CLI()

@callbacks.stdin("contents") # "contents" is the name of the argument to place STDIN into
@cli.command()
def command(contents: str):
    print(contents)

cli()
```
Providing a value normally
```
$ python3 example.py command --contents test
test
```
Providing content via stdin
```
$ echo hi | python3 example.py command
hi

```
Note that if the command is not given input either via a regular argument, or via stdin, the `stdin.read()`  call will block