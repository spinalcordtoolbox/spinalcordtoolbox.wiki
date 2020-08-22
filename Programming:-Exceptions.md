In general, try not to try (if problem is anticipated, check at the source).

Below are examples of how exceptions can be handled.

General exception:
```python
if something_right:
  # do something
elif something_wrong:
  raise Exception("Something is wrong: XYZ")
```

Specific exceptions:
```python
x = 10
if x > 5:
    raise ValueError("x should not exceed 5. The value of x was: {}".format(x))
```

Within a `try` clause, for a specific exception:
```python
try:
   1 / 0
except ZeroDivisionError:
   raise ValueError("You cannot divide by zero!")
```

And for a general exception:
```python
try:
   something_right
except Exception as e:
   raise Exception("Some exception occurred: {}".format(e))
```

In some cases, you don't need to raise the exception. Only mention it:
```python
try:
   something_right
except Exception as e:
   logger.warning("Some exception occurred: {}".format(e))
```

More info at: https://docs.python.org/3/tutorial/errors.html