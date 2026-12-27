## Custom Reverse Iterator using Iterator Protocol
A custom reverse iterator in Python can be implemented using the iterator protocol. 
By defining **`__iter__`** and **`__next__`**, we can generate floating-point values in descending order, one at a time, without creating an intermediate list.


```python
class Riterator:
    def __init__(self, start, stop, step=0.5):
        self.start = start
        self.stop = stop
        self.step = step

    def __iter__(self):
        return self

    def __next__(self):
        if self.start <= self.stop:
            raise StopIteration
        value = round(self.start, 2)
        self.start = self.start - self.step
        return value
```

```console
>>> reverse = Riterator(5, 1)
>>> for item in reverse:
...     print(item)
...
5
4.5
4.0
3.5
3.0
2.5
2.0
1.5
```

```console
>>> reverse = Riterator(5, 1)
>>>
>>> next(reverse)
5
>>> next(reverse)
4.5
>>> next(reverse)
4.0
>>> next(reverse)
3.5
>>> next(reverse)
3.0
>>> next(reverse)
2.5
>>> next(reverse)
2.0
>>> next(reverse)
1.5
>>> next(reverse)
Traceback (most recent call last):
  File "<python-input-14>", line 1, in <module>
    next(reverse)
    ~~~~^^^^^^^^^
  File "/Users/sandeepsuryaprasad/Documents/droplets/reverse_iterator.py", line 64, in __next__
    raise StopIteration
StopIteration
```
