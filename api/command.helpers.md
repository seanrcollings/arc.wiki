<!-- markdownlint-disable -->

<a href="../../src/arc/command/helpers.py#L0"><img align="right" style="float:right;" src="https://img.shields.io/badge/-source-cccccc?style=flat-square"></a>

# <kbd>module</kbd> `command.helpers`




**Global Variables**
---------------
- **TYPE_CHECKING**


---

<a href="../../src/arc/command/helpers.py#L18"><img align="right" style="float:right;" src="https://img.shields.io/badge/-source-cccccc?style=flat-square"></a>

## <kbd>class</kbd> `CommandMixin`







---

<a href="../../src/arc/command/helpers.py#L22"><img align="right" style="float:right;" src="https://img.shields.io/badge/-source-cccccc?style=flat-square"></a>

### <kbd>method</kbd> `assert_args_filled`

```python
assert_args_filled()
```






---

<a href="../../src/arc/command/helpers.py#L28"><img align="right" style="float:right;" src="https://img.shields.io/badge/-source-cccccc?style=flat-square"></a>

## <kbd>class</kbd> `ParamProxy`




<a href="../../src/arc/command/helpers.py#L29"><img align="right" style="float:right;" src="https://img.shields.io/badge/-source-cccccc?style=flat-square"></a>

### <kbd>method</kbd> `__init__`

```python
__init__(param: 'Parameter', annotation: 'type')
```









---

<a href="../../src/arc/command/helpers.py#L37"><img align="right" style="float:right;" src="https://img.shields.io/badge/-source-cccccc?style=flat-square"></a>

## <kbd>class</kbd> `ArgBuilder`




<a href="../../src/arc/command/helpers.py#L38"><img align="right" style="float:right;" src="https://img.shields.io/badge/-source-cccccc?style=flat-square"></a>

### <kbd>method</kbd> `__init__`

```python
__init__(function)
```






---

#### <kbd>property</kbd> args





---

#### <kbd>property</kbd> hidden_args







---

<a href="../../src/arc/command/helpers.py#L68"><img align="right" style="float:right;" src="https://img.shields.io/badge/-source-cccccc?style=flat-square"></a>

### <kbd>method</kbd> `add_arg`

```python
add_arg(param: 'ParamProxy')
```





---

<a href="../../src/arc/command/helpers.py#L83"><img align="right" style="float:right;" src="https://img.shields.io/badge/-source-cccccc?style=flat-square"></a>

### <kbd>method</kbd> `get_meta`

```python
get_meta(**kwargs)
```






---

<a href="../../src/arc/command/helpers.py#L87"><img align="right" style="float:right;" src="https://img.shields.io/badge/-source-cccccc?style=flat-square"></a>

## <kbd>class</kbd> `FunctionWrapper`
Wraps the function associated with a command 

The value returned by __get__ is also a form of wrapper, so this wrapper is a wrapper around a wrapper. While this may seem strange at first, there are a couple of advantages to this approach: 

1. Abstracts away the setup post function assignment (setting up arguments, doc string, etc...). This means that anytime `command.function` is set, the related setup will also be ran. 

2. Because we return a wrapped version of the function (using `@functools.wraps()`) it appears to the outside world to be the original function. However, when called, we can do some extra magic before and after the call that the caller doesn't need to know about. Currently it times the function call, prints out some debug information, and wraps the call in try / catch block for NoOpError and Execution Error 




---

<a href="../../src/arc/command/helpers.py#L129"><img align="right" style="float:right;" src="https://img.shields.io/badge/-source-cccccc?style=flat-square"></a>

### <kbd>method</kbd> `wrapper`

```python
wrapper(function, command: 'Command')
```

Actually where a command's function executes provides some wrapping functionality around the function call 




---

_This file was automatically generated via [lazydocs](https://github.com/ml-tooling/lazydocs)._
