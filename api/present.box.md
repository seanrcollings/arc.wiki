<!-- markdownlint-disable -->

<a href="../../src/arc/present/box.py#L0"><img align="right" style="float:right;" src="https://img.shields.io/badge/-source-cccccc?style=flat-square"></a>

# <kbd>module</kbd> `present.box`




**Global Variables**
---------------
- **justifications**
- **border_styles**

---

<a href="../../src/arc/present/box.py#L32"><img align="right" style="float:right;" src="https://img.shields.io/badge/-source-cccccc?style=flat-square"></a>

## <kbd>function</kbd> `clean`

```python
clean(string)
```

Gets rid of escape sequences 


---

<a href="../../src/arc/present/box.py#L41"><img align="right" style="float:right;" src="https://img.shields.io/badge/-source-cccccc?style=flat-square"></a>

## <kbd>class</kbd> `Box`
"Presenter for creating a Box around provided text 

### Examples:  print(Box('some cool text', padding=2, justify='center')) -> 

 ╭────────────────────╮  │                    │  │                    │  │   some cool text   │  │                    │  │                    │  ╰────────────────────╯ 

Will accept colorized strings 

<a href="../../src/arc/present/box.py#L58"><img align="right" style="float:right;" src="https://img.shields.io/badge/-source-cccccc?style=flat-square"></a>

### <kbd>method</kbd> `__init__`

```python
__init__(
    string: str,
    border: Union[Literal['regular'], Literal['heavy']] = 'regular',
    padding: Union[int, dict[str, int]] = 0,
    justify: Union[Literal['left'], Literal['center'], Literal['right']] = 'left',
    color: Color = '\x1b[37m'
)
```

:param string: String to surround with a box - May be colored :param border: Border style, either 'regular' or 'heavy' defaults to 'regular :param padding: Dictionary containing the padding of each side of the string  defaults to: `{"top": 0, "left": 0, "bottom": 0, "right": 0}`  If all sides are going to have the same padding, can  shorthand it by just passing in that integer :param justify: how to justify the text (left, center, right) defaults to left :param color: What color the border should be. Defaults to white.  Use `arc.color.fg` constants 


---

#### <kbd>property</kbd> border





---

#### <kbd>property</kbd> border_setter







---

<a href="../../src/arc/present/box.py#L129"><img align="right" style="float:right;" src="https://img.shields.io/badge/-source-cccccc?style=flat-square"></a>

### <kbd>method</kbd> `format_line`

```python
format_line(line: str, width: int, cleaned: Optional[str] = None)
```





---

<a href="../../src/arc/present/box.py#L118"><img align="right" style="float:right;" src="https://img.shields.io/badge/-source-cccccc?style=flat-square"></a>

### <kbd>method</kbd> `horizontal_border`

```python
horizontal_border(width, side: str)
```





---

<a href="../../src/arc/present/box.py#L149"><img align="right" style="float:right;" src="https://img.shields.io/badge/-source-cccccc?style=flat-square"></a>

### <kbd>method</kbd> `pad_line`

```python
pad_line(line: str)
```








---

_This file was automatically generated via [lazydocs](https://github.com/ml-tooling/lazydocs)._
