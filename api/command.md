<!-- markdownlint-disable -->

<a href="../../src/arc/command/__init__.py#L0"><img align="right" style="float:right;" src="https://img.shields.io/badge/-source-cccccc?style=flat-square"></a>

# <kbd>module</kbd> `command`




**Global Variables**
---------------
- **context**
- **helpers**
- **command**
- **keyword_command**
- **positional_command**
- **raw_command**
- **command_type**

---

<a href="../../src/arc/command/__init__.py#L12"><img align="right" style="float:right;" src="https://img.shields.io/badge/-source-cccccc?style=flat-square"></a>

## <kbd>function</kbd> `namespace`

```python
namespace(
    name: str,
    function=None,
    command_type=<symbol : KEYWORD>,
    **kwargs
) → Command
```

Creates a Command namespace. 

:param name: name of the namespace / command :param function: optional function to be used  when calling the namespace directly, defaults to no_op :param command_type: Type of the command, defaults to KEYWORD :param context: dict of context values to be used in this namespace and below 




---

_This file was automatically generated via [lazydocs](https://github.com/ml-tooling/lazydocs)._
