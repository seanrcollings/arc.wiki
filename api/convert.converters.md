<!-- markdownlint-disable -->

<a href="../../src/arc/convert/converters.py#L0"><img align="right" style="float:right;" src="https://img.shields.io/badge/-source-cccccc?style=flat-square"></a>

# <kbd>module</kbd> `convert.converters`




**Global Variables**
---------------
- **converter_mapping**

---

<a href="../../src/arc/convert/converters.py#L264"><img align="right" style="float:right;" src="https://img.shields.io/badge/-source-cccccc?style=flat-square"></a>

## <kbd>function</kbd> `get_converter`

```python
get_converter(key: Union[str, type]) → Optional[Type[BaseConverter]]
```






---

<a href="../../src/arc/convert/converters.py#L270"><img align="right" style="float:right;" src="https://img.shields.io/badge/-source-cccccc?style=flat-square"></a>

## <kbd>function</kbd> `is_alias`

```python
is_alias(alias)
```






---

<a href="../../src/arc/convert/converters.py#L274"><img align="right" style="float:right;" src="https://img.shields.io/badge/-source-cccccc?style=flat-square"></a>

## <kbd>function</kbd> `is_enum`

```python
is_enum(annotation: type)
```






---

<a href="../../src/arc/convert/converters.py#L278"><img align="right" style="float:right;" src="https://img.shields.io/badge/-source-cccccc?style=flat-square"></a>

## <kbd>function</kbd> `is_arc_type`

```python
is_arc_type(annotation)
```






---

<a href="../../src/arc/convert/converters.py#L12"><img align="right" style="float:right;" src="https://img.shields.io/badge/-source-cccccc?style=flat-square"></a>

## <kbd>class</kbd> `StringConverter`








---

<a href="../../src/arc/convert/converters.py#L16"><img align="right" style="float:right;" src="https://img.shields.io/badge/-source-cccccc?style=flat-square"></a>

## <kbd>class</kbd> `IntConverter`







---

<a href="../../src/arc/convert/converters.py#L19"><img align="right" style="float:right;" src="https://img.shields.io/badge/-source-cccccc?style=flat-square"></a>

### <kbd>method</kbd> `convert`

```python
convert(value)
```






---

<a href="../../src/arc/convert/converters.py#L25"><img align="right" style="float:right;" src="https://img.shields.io/badge/-source-cccccc?style=flat-square"></a>

## <kbd>class</kbd> `FloatConverter`







---

<a href="../../src/arc/convert/converters.py#L28"><img align="right" style="float:right;" src="https://img.shields.io/badge/-source-cccccc?style=flat-square"></a>

### <kbd>method</kbd> `convert`

```python
convert(value)
```






---

<a href="../../src/arc/convert/converters.py#L35"><img align="right" style="float:right;" src="https://img.shields.io/badge/-source-cccccc?style=flat-square"></a>

## <kbd>class</kbd> `BytesConverter`







---

<a href="../../src/arc/convert/converters.py#L38"><img align="right" style="float:right;" src="https://img.shields.io/badge/-source-cccccc?style=flat-square"></a>

### <kbd>method</kbd> `convert`

```python
convert(value)
```






---

<a href="../../src/arc/convert/converters.py#L42"><img align="right" style="float:right;" src="https://img.shields.io/badge/-source-cccccc?style=flat-square"></a>

## <kbd>class</kbd> `BoolConverter`
Converts a string to a boolean True / true - True False / false - False 




---

<a href="../../src/arc/convert/converters.py#L50"><img align="right" style="float:right;" src="https://img.shields.io/badge/-source-cccccc?style=flat-square"></a>

### <kbd>method</kbd> `convert`

```python
convert(value)
```






---

<a href="../../src/arc/convert/converters.py#L63"><img align="right" style="float:right;" src="https://img.shields.io/badge/-source-cccccc?style=flat-square"></a>

## <kbd>class</kbd> `IntBoolConverter`
Converts an int to a boolean. 0 - False All other ints / floats - True 




---

<a href="../../src/arc/convert/converters.py#L71"><img align="right" style="float:right;" src="https://img.shields.io/badge/-source-cccccc?style=flat-square"></a>

### <kbd>method</kbd> `convert`

```python
convert(value)
```






---

<a href="../../src/arc/convert/converters.py#L78"><img align="right" style="float:right;" src="https://img.shields.io/badge/-source-cccccc?style=flat-square"></a>

## <kbd>class</kbd> `ListConverter`
Converts arguement into an array argument: my_list=1,2,3,4,5,6 return : ["1", "2", "3", "4", "5", "6"] 




---

<a href="../../src/arc/convert/converters.py#L86"><img align="right" style="float:right;" src="https://img.shields.io/badge/-source-cccccc?style=flat-square"></a>

### <kbd>method</kbd> `convert`

```python
convert(value: str)
```






---

<a href="../../src/arc/convert/converters.py#L90"><img align="right" style="float:right;" src="https://img.shields.io/badge/-source-cccccc?style=flat-square"></a>

## <kbd>class</kbd> `FileConverter`
Converts a string to a file handler object /path/to/a/file 




---

<a href="../../src/arc/convert/converters.py#L97"><img align="right" style="float:right;" src="https://img.shields.io/badge/-source-cccccc?style=flat-square"></a>

### <kbd>method</kbd> `convert`

```python
convert(value)
```






---

<a href="../../src/arc/convert/converters.py#L101"><img align="right" style="float:right;" src="https://img.shields.io/badge/-source-cccccc?style=flat-square"></a>

## <kbd>class</kbd> `AliasConverter`
convert string inputs into their appropriate types based on the type alias provided 

Union[int, str] 


    - i: '1234' 
    - o: 1234 


    - i: 'hello' 
    - o: 'hello' 

List[int] 


    - i: '1,2,3,4,5,6' 
    - o: [1, 2, 3, 4, 5, 6] 




---

<a href="../../src/arc/convert/converters.py#L159"><img align="right" style="float:right;" src="https://img.shields.io/badge/-source-cccccc?style=flat-square"></a>

### <kbd>method</kbd> `collection_setup`

```python
collection_setup(collection_alias, value)
```





---

<a href="../../src/arc/convert/converters.py#L122"><img align="right" style="float:right;" src="https://img.shields.io/badge/-source-cccccc?style=flat-square"></a>

### <kbd>method</kbd> `convert`

```python
convert(value)
```





---

<a href="../../src/arc/convert/converters.py#L125"><img align="right" style="float:right;" src="https://img.shields.io/badge/-source-cccccc?style=flat-square"></a>

### <kbd>method</kbd> `convert_alias`

```python
convert_alias(alias: Type[_GenericAlias], value: str) → Any
```





---

<a href="../../src/arc/convert/converters.py#L172"><img align="right" style="float:right;" src="https://img.shields.io/badge/-source-cccccc?style=flat-square"></a>

### <kbd>method</kbd> `convert_list`

```python
convert_list(alias, value)
```





---

<a href="../../src/arc/convert/converters.py#L176"><img align="right" style="float:right;" src="https://img.shields.io/badge/-source-cccccc?style=flat-square"></a>

### <kbd>method</kbd> `convert_set`

```python
convert_set(alias, value)
```





---

<a href="../../src/arc/convert/converters.py#L180"><img align="right" style="float:right;" src="https://img.shields.io/badge/-source-cccccc?style=flat-square"></a>

### <kbd>method</kbd> `convert_tuple`

```python
convert_tuple(alias, value)
```





---

<a href="../../src/arc/convert/converters.py#L145"><img align="right" style="float:right;" src="https://img.shields.io/badge/-source-cccccc?style=flat-square"></a>

### <kbd>method</kbd> `convert_union`

```python
convert_union(alias, value)
```






---

<a href="../../src/arc/convert/converters.py#L194"><img align="right" style="float:right;" src="https://img.shields.io/badge/-source-cccccc?style=flat-square"></a>

## <kbd>class</kbd> `EnumConverter`







---

<a href="../../src/arc/convert/converters.py#L197"><img align="right" style="float:right;" src="https://img.shields.io/badge/-source-cccccc?style=flat-square"></a>

### <kbd>method</kbd> `convert`

```python
convert(value)
```






---

<a href="../../src/arc/convert/converters.py#L210"><img align="right" style="float:right;" src="https://img.shields.io/badge/-source-cccccc?style=flat-square"></a>

## <kbd>class</kbd> `RangeConverter`





---

#### <kbd>property</kbd> range







---

<a href="../../src/arc/convert/converters.py#L214"><img align="right" style="float:right;" src="https://img.shields.io/badge/-source-cccccc?style=flat-square"></a>

### <kbd>method</kbd> `convert`

```python
convert(value: str)
```








---

_This file was automatically generated via [lazydocs](https://github.com/ml-tooling/lazydocs)._
