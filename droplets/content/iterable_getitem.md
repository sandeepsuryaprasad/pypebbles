## **`__getitem__`** as fallback mechanism of **`__iter__`** is not implemented

This implementation uses **`__getitem__`** to generate floating-point values incrementally, rather than implementing the iterator protocol explicitly.
Python uses **`__getitem__`** as fallback mechanism if **`__iter__`** is not implemented.

```python
class Frange:
    def __init__(self, start, stop, step=0.5):
        self.start = start
        self.stop = stop
        self.step = step

    def __getitem__(self, item):
        if self.start > self.stop:
            raise StopIteration
        value = self.start
        self.start = self.start + self.step
        return value
```

```console
>>> for item in Frange(1, 5):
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
```
