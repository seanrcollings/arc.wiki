<!-- markdownlint-disable -->

<a href="../../src/arc/command/command.py#L0"><img align="right" style="float:right;" src="https://img.shields.io/badge/-source-cccccc?style=flat-square"></a>

# <kbd>module</kbd> `command.command`






---

<a href="../../src/arc/command/command.py#L14"><img align="right" style="float:right;" src="https://img.shields.io/badge/-source-cccccc?style=flat-square"></a>

## <kbd>class</kbd> `Command`
Abstract Commad Class, all Command types must inherit from it 

<a href="../../src/arc/command/command.py#L38"><img align="right" style="float:right;" src="https://img.shields.io/badge/-source-cccccc?style=flat-square"></a>

### <kbd>method</kbd> `__init__`

```python
__init__(name: str, function: Callable, context: Optional[Dict] = None)
```






---

#### <kbd>property</kbd> hidden_args







---

<a href="../../src/arc/command/command.py#L204"><img align="right" style="float:right;" src="https://img.shields.io/badge/-source-cccccc?style=flat-square"></a>

### <kbd>method</kbd> `arg_hook`

```python
arg_hook(param, meta) → None
```

`build_args` hook. Can be used to check each of the args it's creating 

---

<a href="../../src/arc/command/command.py#L86"><img align="right" style="float:right;" src="https://img.shields.io/badge/-source-cccccc?style=flat-square"></a>

### <kbd>method</kbd> `base`

```python
base(context: Optional[dict] = None)
```

Decorator to replace the function of the current command 

---

<a href="../../src/arc/command/command.py#L138"><img align="right" style="float:right;" src="https://img.shields.io/badge/-source-cccccc?style=flat-square"></a>

### <kbd>method</kbd> `build_args`

```python
build_args() → uple[dict[str, Option], dict[str, Option]]
```

Builds the args and arc_args collections based on the function definition 

---

<a href="../../src/arc/command/command.py#L221"><img align="right" style="float:right;" src="https://img.shields.io/badge/-source-cccccc?style=flat-square"></a>

### <kbd>method</kbd> `cleanup`

```python
cleanup()
```





---

<a href="../../src/arc/command/command.py#L98"><img align="right" style="float:right;" src="https://img.shields.io/badge/-source-cccccc?style=flat-square"></a>

### <kbd>method</kbd> `create_command`

```python
create_command(name, function, command_type=None, **kwargs)
```

Creates a command object of provided command_type 

Fallback for command type: 
  - provided arguement 
  - command_type of the parent namespace 
  - KeywordCommand 

:returns: the Command object 

---

<a href="../../src/arc/command/command.py#L225"><img align="right" style="float:right;" src="https://img.shields.io/badge/-source-cccccc?style=flat-square"></a>

### <kbd>method</kbd> `ensure_function`

```python
ensure_function(wrapped)
```

Decorator to insure that multiple commands can be created for the same function. 

---

<a href="../../src/arc/command/command.py#L172"><img align="right" style="float:right;" src="https://img.shields.io/badge/-source-cccccc?style=flat-square"></a>

### <kbd>method</kbd> `execute`

```python
execute(command_node: CommandNode)
```

Execution entry point of each command 

:param command_node: CommandNode object created by the parser. None of the Command classes use command_node in their implementation of execute, but they may need to so it passes it currently 

---

<a href="../../src/arc/command/command.py#L120"><img align="right" style="float:right;" src="https://img.shields.io/badge/-source-cccccc?style=flat-square"></a>

### <kbd>method</kbd> `install_command`

```python
install_command(command: 'Command')
```

Installs a command object as a subcommand of the current object 

---

<a href="../../src/arc/command/command.py#L117"><img align="right" style="float:right;" src="https://img.shields.io/badge/-source-cccccc?style=flat-square"></a>

### <kbd>method</kbd> `install_commands`

```python
install_commands(*commands)
```





---

<a href="../../src/arc/command/command.py#L192"><img align="right" style="float:right;" src="https://img.shields.io/badge/-source-cccccc?style=flat-square"></a>

### <kbd>method</kbd> `match_input`

```python
match_input(command_node: CommandNode) → None
```

Matches the input provided by command_node with the command's options and flags. Should mutate state because this function returns None. For example, options values should be set on their respective option in self.options 

:param command_node: ScriptNode object created by the parser Has had the UtilNode stripped away if it existed 

---

<a href="../../src/arc/command/command.py#L181"><img align="right" style="float:right;" src="https://img.shields.io/badge/-source-cccccc?style=flat-square"></a>

### <kbd>method</kbd> `post_execute`

```python
post_execute(value)
```

Post Command Execution Hook by default calls `cleanup` and returns the provided value 

:param value: return value of the command 

---

<a href="../../src/arc/command/command.py#L157"><img align="right" style="float:right;" src="https://img.shields.io/badge/-source-cccccc?style=flat-square"></a>

### <kbd>method</kbd> `pre_execute`

```python
pre_execute(command_node: CommandNode)
```

Pre Command Execution hook. By default, handles a few things behind the scenes 
    - calls `validate_input` 
    - calls `match_input` 

Both of these can be defined in the children classes, and will never need to be called directly by the child class 

---

<a href="../../src/arc/command/command.py#L216"><img align="right" style="float:right;" src="https://img.shields.io/badge/-source-cccccc?style=flat-square"></a>

### <kbd>method</kbd> `propagate_context`

```python
propagate_context(new_context)
```





---

<a href="../../src/arc/command/command.py#L151"><img align="right" style="float:right;" src="https://img.shields.io/badge/-source-cccccc?style=flat-square"></a>

### <kbd>method</kbd> `run`

```python
run(command_node: CommandNode)
```

External interface to execute a command 

---

<a href="../../src/arc/command/command.py#L61"><img align="right" style="float:right;" src="https://img.shields.io/badge/-source-cccccc?style=flat-square"></a>

### <kbd>method</kbd> `subcommand`

```python
subcommand(
    name: Union[str, Collection[str]] = None,
    command_type=None,
    **kwargs
)
```

Create and install a subcommand 

---

<a href="../../src/arc/command/command.py#L208"><img align="right" style="float:right;" src="https://img.shields.io/badge/-source-cccccc?style=flat-square"></a>

### <kbd>method</kbd> `validate_input`

```python
validate_input(command_node) → None
```

Helper function to check if user input is valid, should be overridden by child class 

If it isn't valid, raise a `ValidationError` 




---

_This file was automatically generated via [lazydocs](https://github.com/ml-tooling/lazydocs)._
