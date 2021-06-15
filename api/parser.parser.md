<!-- markdownlint-disable -->

<a href="../../src/arc/parser/parser.py#L0"><img align="right" style="float:right;" src="https://img.shields.io/badge/-source-cccccc?style=flat-square"></a>

# <kbd>module</kbd> `parser.parser`




**Global Variables**
---------------
- **IDENT**

---

<a href="../../src/arc/utils.py#L148"><img align="right" style="float:right;" src="https://img.shields.io/badge/-source-cccccc?style=flat-square"></a>

## <kbd>function</kbd> `parse`

```python
parse(command: Union[List[str], str], handle=True) → CommandNode
```

Convenience wrapper around the tokenizer and parser. 

:param command: string or list of strings to be parsed. If it's a string, it will be split using shlex.split 


---

<a href="../../src/arc/parser/parser.py#L20"><img align="right" style="float:right;" src="https://img.shields.io/badge/-source-cccccc?style=flat-square"></a>

## <kbd>class</kbd> `Tokenizer`
Arc Tokenizer class 

:param data: List of strings to parse. Can split a normal string with shlex.split() 

### Attributes data: Data to be parsed tokens: List of Tokens 

<a href="../../src/arc/parser/parser.py#L42"><img align="right" style="float:right;" src="https://img.shields.io/badge/-source-cccccc?style=flat-square"></a>

### <kbd>method</kbd> `__init__`

```python
__init__(data: List[str])
```








---

<a href="../../src/arc/parser/parser.py#L47"><img align="right" style="float:right;" src="https://img.shields.io/badge/-source-cccccc?style=flat-square"></a>

### <kbd>method</kbd> `tokenize`

```python
tokenize()
```






---

<a href="../../src/arc/parser/parser.py#L88"><img align="right" style="float:right;" src="https://img.shields.io/badge/-source-cccccc?style=flat-square"></a>

## <kbd>class</kbd> `Parser`




<a href="../../src/arc/parser/parser.py#L89"><img align="right" style="float:right;" src="https://img.shields.io/badge/-source-cccccc?style=flat-square"></a>

### <kbd>method</kbd> `__init__`

```python
__init__(tokens)
```








---

<a href="../../src/arc/parser/parser.py#L133"><img align="right" style="float:right;" src="https://img.shields.io/badge/-source-cccccc?style=flat-square"></a>

### <kbd>method</kbd> `consume`

```python
consume(expected_type)
```





---

<a href="../../src/arc/parser/parser.py#L92"><img align="right" style="float:right;" src="https://img.shields.io/badge/-source-cccccc?style=flat-square"></a>

### <kbd>method</kbd> `parse`

```python
parse()
```





---

<a href="../../src/arc/parser/parser.py#L107"><img align="right" style="float:right;" src="https://img.shields.io/badge/-source-cccccc?style=flat-square"></a>

### <kbd>method</kbd> `parse_body`

```python
parse_body()
```





---

<a href="../../src/arc/parser/parser.py#L98"><img align="right" style="float:right;" src="https://img.shields.io/badge/-source-cccccc?style=flat-square"></a>

### <kbd>method</kbd> `parse_command`

```python
parse_command()
```





---

<a href="../../src/arc/parser/parser.py#L128"><img align="right" style="float:right;" src="https://img.shields.io/badge/-source-cccccc?style=flat-square"></a>

### <kbd>method</kbd> `parse_flag`

```python
parse_flag()
```





---

<a href="../../src/arc/parser/parser.py#L121"><img align="right" style="float:right;" src="https://img.shields.io/badge/-source-cccccc?style=flat-square"></a>

### <kbd>method</kbd> `parse_option`

```python
parse_option()
```





---

<a href="../../src/arc/parser/parser.py#L141"><img align="right" style="float:right;" src="https://img.shields.io/badge/-source-cccccc?style=flat-square"></a>

### <kbd>method</kbd> `peek`

```python
peek(idx: int = 0)
```








---

_This file was automatically generated via [lazydocs](https://github.com/ml-tooling/lazydocs)._
