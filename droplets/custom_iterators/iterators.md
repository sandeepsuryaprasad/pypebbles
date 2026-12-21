## Custom Iterator using a Generator Function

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
>>> for item in frange(1, 5, 0.1):
...     print(item)     # step size explicitly passed as 0.1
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
2.0
2.1
2.2
2.3
2.4
2.5
2.6
2.7
2.8
2.9
3.0
3.1
3.2
3.3
3.4
3.5
3.6
3.7
3.8
3.9
4.0
4.1
4.2
4.3
4.4
4.5
4.6
4.7
4.8
4.9
5.0
```
Since generators are iterators, we can feeding the generator to `next` function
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
