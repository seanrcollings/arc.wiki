<!-- markdownlint-disable -->

<a href="../../src/arc/convert/base_converter.py#L0"><img align="right" style="float:right;" src="https://img.shields.io/badge/-source-cccccc?style=flat-square"></a>

# <kbd>module</kbd> `convert.base_converter`






---

<a href="../../src/arc/convert/base_converter.py#L5"><img align="right" style="float:right;" src="https://img.shields.io/badge/-source-cccccc?style=flat-square"></a>

## <kbd>class</kbd> `BaseConverter`
Base Converter, all converters must inherit from this converter 

<a href="../../src/arc/convert/base_converter.py#L8"><img align="right" style="float:right;" src="https://img.shields.io/badge/-source-cccccc?style=flat-square"></a>

### <kbd>method</kbd> `__init__`

```python
__init__(annotation)
```






---

#### <kbd>property</kbd> convert_to

Specifies conversion type 

String that specifies what type the converter is supposed to convert the value into 



---

<a href="../../src/arc/convert/base_converter.py#L11"><img align="right" style="float:right;" src="https://img.shields.io/badge/-source-cccccc?style=flat-square"></a>

### <kbd>method</kbd> `convert`

```python
convert(value: str) → Any
```

Method that converts the string sent, to it's desired type. 


---

<a href="../../src/arc/convert/base_converter.py#L26"><img align="right" style="float:right;" src="https://img.shields.io/badge/-source-cccccc?style=flat-square"></a>

## <kbd>class</kbd> `TypeConverter`







---

<a href="../../src/arc/convert/base_converter.py#L29"><img align="right" style="float:right;" src="https://img.shields.io/badge/-source-cccccc?style=flat-square"></a>

### <kbd>method</kbd> `convert`

```python
convert(value: str)
```








---

_This file was automatically generated via [lazydocs](https://github.com/ml-tooling/lazydocs)._
