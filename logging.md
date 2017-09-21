## Using the logger:

You can get the SCT logger from the `sct_util` module:

* Typical usage in a class
```python
import sct_util as sct

class MyClass(object):
    def __init__(self):
        self.log = sct.log

   def a_class(self)
        self.log.debug("{}.a_class has just been called".format(self))
        self.log.info("Some useful info for lamda users")
```

* Typical usage in a method

```python
def my_method():
    sct.log.warning("my_method is being deprecate, please use my_better_method instead")
```
### log levels and print good practice
https://docs.python.org/2/howto/logging.html

