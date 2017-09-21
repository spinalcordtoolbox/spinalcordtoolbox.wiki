## Using the logger:

You can get the SCT logger from the `sct_util` module:

```python
import sct_util as sct

class MyClass(object):
    def __init__(self):
        self.log = sct.log

   def a_class(self)
        self.log.debug("{}.a_class has just been called".format(self))
        self.log.info("Some useful info for lamda users")
```