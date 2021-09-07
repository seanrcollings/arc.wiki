This covers the more advanced syntax for arc arguments. It is reccomended you at least read the [basics](./Arguments%20Basic.md) before jumping into this doc.

Before getting into the syntax, let's look at the things that it can allow you to do:
- Define a different name for the argument on the command line
- Give the argument a single-character alias (`--flag => -f`)
- Specifiy the type of argument (postional, keyword, flag) explicitly
- Define argument-specific hooks

Now, with some of the uses out of the way, we can dive into the syntax! Arc uses the `typing.Annotated` type to embed additional information about an argument into it's type annotation. If you're not familiar with `Annotated` you can read more [here](https://docs.python.org/3/library/typing.html#typing.Annotated), but essentially it's a way to attach to run-time specific meta-data to a Python type annotation.

Arc expects meta-data as the second argument to the `Annotated` type as an instance of `arc.Meta`. For example, to define a keyword argument, with the name `some-val` and the short-name `v`, you could do the following:

```py
from typing import Annotated
from arc import Meta, CLI, ParamType

cli = CLI()


@cli.subcommand()
def command(val: Annotated[int, Meta(type=ParamType.KEY, name="some-val", short="v")]):
    print(val)


cli()
```