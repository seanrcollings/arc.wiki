<!-- markdownlint-disable -->

<a href="../../src/arc/command/command_type.py#L0"><img align="right" style="float:right;" src="https://img.shields.io/badge/-source-cccccc?style=flat-square"></a>

# <kbd>module</kbd> `command.command_type`





---

<a href="../../src/arc/command/command_type.py#L49"><img align="right" style="float:right;" src="https://img.shields.io/badge/-source-cccccc?style=flat-square"></a>

## <kbd>function</kbd> `command_factory`

```python
command_factory(name, function, command_type=<symbol : KEYWORD>, **kwargs)
```






---

<a href="../../src/arc/command/command_type.py#L6"><img align="right" style="float:right;" src="https://img.shields.io/badge/-source-cccccc?style=flat-square"></a>

## <kbd>class</kbd> `CommandType`







---

<a href="../../src/arc/command/command_type.py#L27"><img align="right" style="float:right;" src="https://img.shields.io/badge/-source-cccccc?style=flat-square"></a>

### <kbd>classmethod</kbd> `add_command_type`

```python
add_command_type(type_name: str, type_class: Type[Command])
```

Enables the addition of Custom command classes to modulate Arc's behavior 

:param type_name: the name to be identified with the type. Will be uppercased  type_name = "test" -> CommandType.TEST 

:param type_class: The Command type class, must inherit from Command 

---

<a href="../../src/arc/command/command_type.py#L42"><img align="right" style="float:right;" src="https://img.shields.io/badge/-source-cccccc?style=flat-square"></a>

### <kbd>classmethod</kbd> `get_command_type`

```python
get_command_type(command: Command)
```








---

_This file was automatically generated via [lazydocs](https://github.com/ml-tooling/lazydocs)._
