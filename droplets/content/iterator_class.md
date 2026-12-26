## Implementation of Custom Floating-Point Iterator using Iterator protocol

Python's built-in range() supports only integer values. To iterate over a sequence of floating-point numbers, we can implement a custom Frange class using Python's iterator protocol. 
By defining **`__iter__`** and **`__next__`**, the class can generate values incrementally and be used directly in a for loop, just like a built-in iterable.

```python
class Frange:
    def __init__(self, start, stop, interval=0.5):
        self.start = start
        self.stop = stop
        self.interval = interval

    def __iter__(self):
        return self

    def __next__(self):
        if self.start > self.stop:
            raise StopIteration
        value = self.start
        self.start = self.start + self.interval
        return value
```
Iterating over `frange` objecting using `for` loop
```console
>>> frange = Frange(1, 5)
>>>
>>> for item in frange:
...     print(item)
...
1
1.5
2.0
2.5
3.0
3.5
4.0
4.5
5.0
>>>
```
Feeding `frange` object on `next` function
```console
>>> frange = Frange(1, 5)
>>>
>>> next(frange)
1
>>> next(frange)
1.5
>>> next(frange)
2.0
>>> next(frange)
2.5
>>> next(frange)
3.0
>>> next(frange)
3.5
>>> next(frange)
4.0
>>> next(frange)
4.5
>>> next(frange)
5.0
>>> next(frange)
Traceback (most recent call last):
  File "<python-input-14>", line 1, in <module>
    next(frange)
    ~~~~^^^^^^^^
  File "/Users/sandeepsuryaprasad/Documents/droplets/iterator_class.py", line 47, in __next__
    raise StopIteration
StopIteration
>>>
```
