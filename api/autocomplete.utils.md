<!-- markdownlint-disable -->

<a href="../../src/arc/autocomplete/utils.py#L0"><img align="right" style="float:right;" src="https://img.shields.io/badge/-source-cccccc?style=flat-square"></a>

# <kbd>module</kbd> `autocomplete.utils`





---

<a href="../../src/arc/autocomplete/utils.py#L4"><img align="right" style="float:right;" src="https://img.shields.io/badge/-source-cccccc?style=flat-square"></a>

## <kbd>function</kbd> `is_empty`

```python
is_empty(lst: list)
```






---

<a href="../../src/arc/autocomplete/utils.py#L8"><img align="right" style="float:right;" src="https://img.shields.io/badge/-source-cccccc?style=flat-square"></a>

## <kbd>function</kbd> `maybe_break`

```python
maybe_break(shell)
```






---

<a href="../../src/arc/autocomplete/utils.py#L15"><img align="right" style="float:right;" src="https://img.shields.io/badge/-source-cccccc?style=flat-square"></a>

## <kbd>function</kbd> `current_namespace`

```python
current_namespace(command: Command, namespace: list) → uple[list[str], Command]
```

Takes in a command object and navigates down it's subcommand tree via the namespace list, when a namespace isn't a valid subcommand, it will break out and return the last valid one 




---

_This file was automatically generated via [lazydocs](https://github.com/ml-tooling/lazydocs)._
