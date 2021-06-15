<!-- markdownlint-disable -->

<a href="../../src/arc/config/base.py#L0"><img align="right" style="float:right;" src="https://img.shields.io/badge/-source-cccccc?style=flat-square"></a>

# <kbd>module</kbd> `config.base`




**Global Variables**
---------------
- **converter_mapping**


---

<a href="../../src/arc/config/base.py#L11"><img align="right" style="float:right;" src="https://img.shields.io/badge/-source-cccccc?style=flat-square"></a>

## <kbd>class</kbd> `Field`








---

<a href="../../src/arc/config/base.py#L19"><img align="right" style="float:right;" src="https://img.shields.io/badge/-source-cccccc?style=flat-square"></a>

## <kbd>class</kbd> `ConfigMeta`







---

<a href="../../src/arc/config/base.py#L29"><img align="right" style="float:right;" src="https://img.shields.io/badge/-source-cccccc?style=flat-square"></a>

### <kbd>method</kbd> `get_fields`

```python
get_fields(dct: dict) → Optional[Dict[str, Field]]
```





---

<a href="../../src/arc/config/base.py#L52"><img align="right" style="float:right;" src="https://img.shields.io/badge/-source-cccccc?style=flat-square"></a>

### <kbd>method</kbd> `get_slots`

```python
get_slots(fields: Dict[str, Field])
```





---

<a href="../../src/arc/config/base.py#L47"><img align="right" style="float:right;" src="https://img.shields.io/badge/-source-cccccc?style=flat-square"></a>

### <kbd>method</kbd> `set_fields`

```python
set_fields(dct: dict, fields: Dict[str, Field])
```






---

<a href="../../src/arc/config/base.py#L58"><img align="right" style="float:right;" src="https://img.shields.io/badge/-source-cccccc?style=flat-square"></a>

## <kbd>class</kbd> `ConfigBase`




<a href="../../src/arc/config/base.py#L59"><img align="right" style="float:right;" src="https://img.shields.io/badge/-source-cccccc?style=flat-square"></a>

### <kbd>method</kbd> `__init__`

```python
__init__(**data)
```








---

<a href="../../src/arc/config/base.py#L67"><img align="right" style="float:right;" src="https://img.shields.io/badge/-source-cccccc?style=flat-square"></a>

### <kbd>method</kbd> `from_file`

```python
from_file(filename: str, required: bool = False)
```





---

<a href="../../src/arc/config/base.py#L86"><img align="right" style="float:right;" src="https://img.shields.io/badge/-source-cccccc?style=flat-square"></a>

### <kbd>method</kbd> `parse`

```python
parse(lines: List[str])
```





---

<a href="../../src/arc/config/base.py#L102"><img align="right" style="float:right;" src="https://img.shields.io/badge/-source-cccccc?style=flat-square"></a>

### <kbd>method</kbd> `set_values`

```python
set_values(parsed: dict)
```








---

_This file was automatically generated via [lazydocs](https://github.com/ml-tooling/lazydocs)._
