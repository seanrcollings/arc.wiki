<!-- markdownlint-disable -->

<a href="../../src/arc/prompt/questions.py#L0"><img align="right" style="float:right;" src="https://img.shields.io/badge/-source-cccccc?style=flat-square"></a>

# <kbd>module</kbd> `prompt.questions`





---

<a href="../../src/arc/prompt/questions.py#L9"><img align="right" style="float:right;" src="https://img.shields.io/badge/-source-cccccc?style=flat-square"></a>

## <kbd>function</kbd> `is_int`

```python
is_int(f)
```






---

<a href="../../src/arc/prompt/questions.py#L19"><img align="right" style="float:right;" src="https://img.shields.io/badge/-source-cccccc?style=flat-square"></a>

## <kbd>function</kbd> `is_list`

```python
is_list(f)
```






---

<a href="../../src/arc/prompt/questions.py#L26"><img align="right" style="float:right;" src="https://img.shields.io/badge/-source-cccccc?style=flat-square"></a>

## <kbd>class</kbd> `QuestionError`








---

<a href="../../src/arc/prompt/questions.py#L30"><img align="right" style="float:right;" src="https://img.shields.io/badge/-source-cccccc?style=flat-square"></a>

## <kbd>class</kbd> `Question`







---

<a href="../../src/arc/prompt/questions.py#L35"><img align="right" style="float:right;" src="https://img.shields.io/badge/-source-cccccc?style=flat-square"></a>

### <kbd>method</kbd> `handle_answer`

```python
handle_answer(answer: str) → ~T
```

Handles the user's input for the question 

---

<a href="../../src/arc/prompt/questions.py#L31"><img align="right" style="float:right;" src="https://img.shields.io/badge/-source-cccccc?style=flat-square"></a>

### <kbd>method</kbd> `render`

```python
render() → str
```

Returns a string repersentation of the question 


---

<a href="../../src/arc/prompt/questions.py#L43"><img align="right" style="float:right;" src="https://img.shields.io/badge/-source-cccccc?style=flat-square"></a>

## <kbd>class</kbd> `MultipleChoiceQuestion`




<a href="../../src/arc/prompt/questions.py#L44"><img align="right" style="float:right;" src="https://img.shields.io/badge/-source-cccccc?style=flat-square"></a>

### <kbd>method</kbd> `__init__`

```python
__init__(choices: list, multiple_answer: bool = False)
```








---

<a href="../../src/arc/prompt/questions.py#L61"><img align="right" style="float:right;" src="https://img.shields.io/badge/-source-cccccc?style=flat-square"></a>

### <kbd>method</kbd> `handle_answer`

```python
handle_answer(answer: str)
```





---

<a href="../../src/arc/prompt/questions.py#L48"><img align="right" style="float:right;" src="https://img.shields.io/badge/-source-cccccc?style=flat-square"></a>

### <kbd>method</kbd> `render`

```python
render() → str
```






---

<a href="../../src/arc/prompt/questions.py#L78"><img align="right" style="float:right;" src="https://img.shields.io/badge/-source-cccccc?style=flat-square"></a>

## <kbd>class</kbd> `RangeQuestion`




<a href="../../src/arc/prompt/questions.py#L79"><img align="right" style="float:right;" src="https://img.shields.io/badge/-source-cccccc?style=flat-square"></a>

### <kbd>method</kbd> `__init__`

```python
__init__(min: int, max: int)
```








---

<a href="../../src/arc/prompt/questions.py#L10"><img align="right" style="float:right;" src="https://img.shields.io/badge/-source-cccccc?style=flat-square"></a>

### <kbd>function</kbd> `wrapper`

```python
wrapper(inst, answer: str, *args, **kwargs)
```





---

<a href="../../src/arc/prompt/questions.py#L83"><img align="right" style="float:right;" src="https://img.shields.io/badge/-source-cccccc?style=flat-square"></a>

### <kbd>method</kbd> `render`

```python
render() → str
```








---

_This file was automatically generated via [lazydocs](https://github.com/ml-tooling/lazydocs)._
