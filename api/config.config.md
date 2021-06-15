<!-- markdownlint-disable -->

<a href="../../src/arc/config/config.py#L0"><img align="right" style="float:right;" src="https://img.shields.io/badge/-source-cccccc?style=flat-square"></a>

# <kbd>module</kbd> `config.config`




**Global Variables**
---------------
- **converter_mapping**


---

<a href="../../src/arc/config/config.py#L11"><img align="right" style="float:right;" src="https://img.shields.io/badge/-source-cccccc?style=flat-square"></a>

## <kbd>class</kbd> `Config`







---

<a href="../../src/arc/config/config.py#L20"><img align="right" style="float:right;" src="https://img.shields.io/badge/-source-cccccc?style=flat-square"></a>

### <kbd>method</kbd> `add_converter`

```python
add_converter(cls: Type[BaseConverter])
```

Adds a converter to self.converters :param cls: The Custom converter to be added. Must inherit from BaseConverter 

:raises ArcError: if cls is not a sublcass of BaseConverter 

---

<a href="../../src/arc/config/config.py#L32"><img align="right" style="float:right;" src="https://img.shields.io/badge/-source-cccccc?style=flat-square"></a>

### <kbd>method</kbd> `get_converter`

```python
get_converter(key: Union[str, type])
```








---

_This file was automatically generated via [lazydocs](https://github.com/ml-tooling/lazydocs)._
