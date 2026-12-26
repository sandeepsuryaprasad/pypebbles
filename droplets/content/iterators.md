## Custom Iterator using a Generator Function

Python's built-in **`range`** function supports only integer values. When working with floating-point numbers, we can create a custom range function using a generator. The following implementation uses **`yield`** to generate values incrementally, allowing us to iterate over a sequence of floating-point numbers without creating a list in memory.

```python
def frange(start, stop, step=0.5):
    """Generate a sequence of floating-point values within a specified range."""
    while start < stop:
        yield round(start, 2)
        start = start + step
```
Feeding the generator to a `for` loop
```console
>>> for item in frange(1, 5):
...     print(item)       # The default step size is 0.5 
...
1
1.5
2.0
2.5
3.0
3.5
4.0
4.5
>>>
```
Feeding the generator to a `for` loop by passing custom step value
```console
>>> for item in frange(1, 2, 0.1):
...     print(item)
...
1
1.1
1.2
1.3
1.4
1.5
1.6
1.7
1.8
1.9
```
Since generators are iterators, we can feed the generator to `next` function
```console
>>> f = frange(1, 5)
>>>
>>> type(f)
<class 'generator'>
>>>
>>> next(f)
1
>>> next(f)
1.5
>>> next(f)
2.0
>>> next(f)
2.5
>>> next(f)
3.0
>>> next(f)
3.5
>>> next(f)
4.0
>>> next(f)
4.5
>>> next(f)
Traceback (most recent call last):
  File "<python-input-28>", line 1, in <module>
    next(f)
    ~~~~^^^
StopIteration
```
