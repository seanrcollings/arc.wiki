<!-- markdownlint-disable -->

<a href="../../src/arc/present/loaders.py#L0"><img align="right" style="float:right;" src="https://img.shields.io/badge/-source-cccccc?style=flat-square"></a>

# <kbd>module</kbd> `present.loaders`




**Global Variables**
---------------
- **default**


---

<a href="../../src/arc/present/loaders.py#L7"><img align="right" style="float:right;" src="https://img.shields.io/badge/-source-cccccc?style=flat-square"></a>

## <kbd>class</kbd> `Styler`
Base Class for Stylers 




---

<a href="../../src/arc/present/loaders.py#L13"><img align="right" style="float:right;" src="https://img.shields.io/badge/-source-cccccc?style=flat-square"></a>

### <kbd>method</kbd> `style_empty`

```python
style_empty(string: 'str', index: 'int', loader: 'Loader')
```





---

<a href="../../src/arc/present/loaders.py#L10"><img align="right" style="float:right;" src="https://img.shields.io/badge/-source-cccccc?style=flat-square"></a>

### <kbd>method</kbd> `style_full`

```python
style_full(string: 'str', index: 'int', loader: 'Loader')
```






---

<a href="../../src/arc/present/loaders.py#L20"><img align="right" style="float:right;" src="https://img.shields.io/badge/-source-cccccc?style=flat-square"></a>

## <kbd>class</kbd> `Transiton`




<a href="../../src/arc/present/loaders.py#L21"><img align="right" style="float:right;" src="https://img.shields.io/badge/-source-cccccc?style=flat-square"></a>

### <kbd>method</kbd> `__init__`

```python
__init__(from_c: 'RGB', to_c: 'RGB')
```








---

<a href="../../src/arc/present/loaders.py#L13"><img align="right" style="float:right;" src="https://img.shields.io/badge/-source-cccccc?style=flat-square"></a>

### <kbd>method</kbd> `style_empty`

```python
style_empty(string: 'str', index: 'int', loader: 'Loader')
```





---

<a href="../../src/arc/present/loaders.py#L25"><img align="right" style="float:right;" src="https://img.shields.io/badge/-source-cccccc?style=flat-square"></a>

### <kbd>method</kbd> `style_full`

```python
style_full(string: 'str', index: 'int', loader: 'Loader')
```






---

<a href="../../src/arc/present/loaders.py#L36"><img align="right" style="float:right;" src="https://img.shields.io/badge/-source-cccccc?style=flat-square"></a>

## <kbd>class</kbd> `Loader`




<a href="../../src/arc/present/loaders.py#L37"><img align="right" style="float:right;" src="https://img.shields.io/badge/-source-cccccc?style=flat-square"></a>

### <kbd>method</kbd> `__init__`

```python
__init__(
    start: 'float' = 0,
    segments: 'int' = 100,
    format_str='{bar}',
    styler: 'Styler' = <Styler object at 0x7f46600f0d00>
)
```






---

#### <kbd>property</kbd> done





---

#### <kbd>property</kbd> percent







---

<a href="../../src/arc/present/loaders.py#L81"><img align="right" style="float:right;" src="https://img.shields.io/badge/-source-cccccc?style=flat-square"></a>

### <kbd>method</kbd> `clear`

```python
clear()
```





---

<a href="../../src/arc/present/loaders.py#L74"><img align="right" style="float:right;" src="https://img.shields.io/badge/-source-cccccc?style=flat-square"></a>

### <kbd>method</kbd> `print`

```python
print()
```





---

<a href="../../src/arc/present/loaders.py#L66"><img align="right" style="float:right;" src="https://img.shields.io/badge/-source-cccccc?style=flat-square"></a>

### <kbd>method</kbd> `render`

```python
render()
```





---

<a href="../../src/arc/present/loaders.py#L69"><img align="right" style="float:right;" src="https://img.shields.io/badge/-source-cccccc?style=flat-square"></a>

### <kbd>method</kbd> `update`

```python
update(value)
```






---

<a href="../../src/arc/present/loaders.py#L85"><img align="right" style="float:right;" src="https://img.shields.io/badge/-source-cccccc?style=flat-square"></a>

## <kbd>class</kbd> `BarLoader`




<a href="../../src/arc/present/loaders.py#L89"><img align="right" style="float:right;" src="https://img.shields.io/badge/-source-cccccc?style=flat-square"></a>

### <kbd>method</kbd> `__init__`

```python
__init__(full=None, empty=None, *args, **kwargs)
```






---

#### <kbd>property</kbd> done





---

#### <kbd>property</kbd> percent







---

<a href="../../src/arc/present/loaders.py#L81"><img align="right" style="float:right;" src="https://img.shields.io/badge/-source-cccccc?style=flat-square"></a>

### <kbd>method</kbd> `clear`

```python
clear()
```





---

<a href="../../src/arc/present/loaders.py#L74"><img align="right" style="float:right;" src="https://img.shields.io/badge/-source-cccccc?style=flat-square"></a>

### <kbd>method</kbd> `print`

```python
print()
```





---

<a href="../../src/arc/present/loaders.py#L96"><img align="right" style="float:right;" src="https://img.shields.io/badge/-source-cccccc?style=flat-square"></a>

### <kbd>method</kbd> `render`

```python
render()
```





---

<a href="../../src/arc/present/loaders.py#L69"><img align="right" style="float:right;" src="https://img.shields.io/badge/-source-cccccc?style=flat-square"></a>

### <kbd>method</kbd> `update`

```python
update(value)
```






---

<a href="../../src/arc/present/loaders.py#L106"><img align="right" style="float:right;" src="https://img.shields.io/badge/-source-cccccc?style=flat-square"></a>

## <kbd>class</kbd> `SlantLoader`




<a href="../../src/arc/present/loaders.py#L89"><img align="right" style="float:right;" src="https://img.shields.io/badge/-source-cccccc?style=flat-square"></a>

### <kbd>method</kbd> `__init__`

```python
__init__(full=None, empty=None, *args, **kwargs)
```






---

#### <kbd>property</kbd> done





---

#### <kbd>property</kbd> percent







---

<a href="../../src/arc/present/loaders.py#L81"><img align="right" style="float:right;" src="https://img.shields.io/badge/-source-cccccc?style=flat-square"></a>

### <kbd>method</kbd> `clear`

```python
clear()
```





---

<a href="../../src/arc/present/loaders.py#L74"><img align="right" style="float:right;" src="https://img.shields.io/badge/-source-cccccc?style=flat-square"></a>

### <kbd>method</kbd> `print`

```python
print()
```





---

<a href="../../src/arc/present/loaders.py#L96"><img align="right" style="float:right;" src="https://img.shields.io/badge/-source-cccccc?style=flat-square"></a>

### <kbd>method</kbd> `render`

```python
render()
```





---

<a href="../../src/arc/present/loaders.py#L69"><img align="right" style="float:right;" src="https://img.shields.io/badge/-source-cccccc?style=flat-square"></a>

### <kbd>method</kbd> `update`

```python
update(value)
```






---

<a href="../../src/arc/present/loaders.py#L111"><img align="right" style="float:right;" src="https://img.shields.io/badge/-source-cccccc?style=flat-square"></a>

## <kbd>class</kbd> `RectangleLoader`




<a href="../../src/arc/present/loaders.py#L89"><img align="right" style="float:right;" src="https://img.shields.io/badge/-source-cccccc?style=flat-square"></a>

### <kbd>method</kbd> `__init__`

```python
__init__(full=None, empty=None, *args, **kwargs)
```






---

#### <kbd>property</kbd> done





---

#### <kbd>property</kbd> percent







---

<a href="../../src/arc/present/loaders.py#L81"><img align="right" style="float:right;" src="https://img.shields.io/badge/-source-cccccc?style=flat-square"></a>

### <kbd>method</kbd> `clear`

```python
clear()
```





---

<a href="../../src/arc/present/loaders.py#L74"><img align="right" style="float:right;" src="https://img.shields.io/badge/-source-cccccc?style=flat-square"></a>

### <kbd>method</kbd> `print`

```python
print()
```





---

<a href="../../src/arc/present/loaders.py#L96"><img align="right" style="float:right;" src="https://img.shields.io/badge/-source-cccccc?style=flat-square"></a>

### <kbd>method</kbd> `render`

```python
render()
```





---

<a href="../../src/arc/present/loaders.py#L69"><img align="right" style="float:right;" src="https://img.shields.io/badge/-source-cccccc?style=flat-square"></a>

### <kbd>method</kbd> `update`

```python
update(value)
```






---

<a href="../../src/arc/present/loaders.py#L116"><img align="right" style="float:right;" src="https://img.shields.io/badge/-source-cccccc?style=flat-square"></a>

## <kbd>class</kbd> `Pacman`




<a href="../../src/arc/present/loaders.py#L120"><img align="right" style="float:right;" src="https://img.shields.io/badge/-source-cccccc?style=flat-square"></a>

### <kbd>method</kbd> `__init__`

```python
__init__(*args, **kwargs)
```






---

#### <kbd>property</kbd> done





---

#### <kbd>property</kbd> percent







---

<a href="../../src/arc/present/loaders.py#L81"><img align="right" style="float:right;" src="https://img.shields.io/badge/-source-cccccc?style=flat-square"></a>

### <kbd>method</kbd> `clear`

```python
clear()
```





---

<a href="../../src/arc/present/loaders.py#L133"><img align="right" style="float:right;" src="https://img.shields.io/badge/-source-cccccc?style=flat-square"></a>

### <kbd>method</kbd> `pacman`

```python
pacman()
```





---

<a href="../../src/arc/present/loaders.py#L74"><img align="right" style="float:right;" src="https://img.shields.io/badge/-source-cccccc?style=flat-square"></a>

### <kbd>method</kbd> `print`

```python
print()
```





---

<a href="../../src/arc/present/loaders.py#L66"><img align="right" style="float:right;" src="https://img.shields.io/badge/-source-cccccc?style=flat-square"></a>

### <kbd>method</kbd> `render`

```python
render()
```





---

<a href="../../src/arc/present/loaders.py#L139"><img align="right" style="float:right;" src="https://img.shields.io/badge/-source-cccccc?style=flat-square"></a>

### <kbd>method</kbd> `update`

```python
update(value)
```








---

_This file was automatically generated via [lazydocs](https://github.com/ml-tooling/lazydocs)._
