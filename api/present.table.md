<!-- markdownlint-disable -->

<a href="../../src/arc/present/table.py#L0"><img align="right" style="float:right;" src="https://img.shields.io/badge/-source-cccccc?style=flat-square"></a>

# <kbd>module</kbd> `present.table`




**Global Variables**
---------------
- **justifications**
- **DEFAULT_COLUMN**


---

<a href="../../src/arc/present/table.py#L7"><img align="right" style="float:right;" src="https://img.shields.io/badge/-source-cccccc?style=flat-square"></a>

## <kbd>class</kbd> `ColumnBase`








---

<a href="../../src/arc/present/table.py#L11"><img align="right" style="float:right;" src="https://img.shields.io/badge/-source-cccccc?style=flat-square"></a>

## <kbd>class</kbd> `Column`








---

<a href="../../src/arc/present/table.py#L48"><img align="right" style="float:right;" src="https://img.shields.io/badge/-source-cccccc?style=flat-square"></a>

## <kbd>class</kbd> `Table`




<a href="../../src/arc/present/table.py#L49"><img align="right" style="float:right;" src="https://img.shields.io/badge/-source-cccccc?style=flat-square"></a>

### <kbd>method</kbd> `__init__`

```python
__init__(
    columns: list,
    rows: Sequence[Union[Sequence[Any], dict[str, Any]]],
    format_column=<function _format_column at 0x7f46600f78b0>,
    format_cell=<function _format_cell at 0x7f46600f7940>
)
```








---

<a href="../../src/arc/present/table.py#L83"><img align="right" style="float:right;" src="https://img.shields.io/badge/-source-cccccc?style=flat-square"></a>

### <kbd>method</kbd> `formatter`

```python
formatter(
    string,
    width=20,
    align='<',
    tcolor='\x1b[32m',
    bcolor='',
    style='\x1b[1m'
)
```





---

<a href="../../src/arc/present/table.py#L89"><img align="right" style="float:right;" src="https://img.shields.io/badge/-source-cccccc?style=flat-square"></a>

### <kbd>method</kbd> `resize_columns`

```python
resize_columns(pad: int = 0)
```








---

_This file was automatically generated via [lazydocs](https://github.com/ml-tooling/lazydocs)._
