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

## Activating the logger in a command line script
First thing in you program, set the log to stdout 

```python
if __name__ == "__main__":
    sct.start_stream_logger()
    # call main function
    main()
```

Adding log to a file
```python
def method_that_print_to_stdout_and_a_file():
    ## if /tmp/a_log_file.log exist, log is append, this is the default behavior
    file_handler = sct.add_file_handler_to_logger(filename="/tmp/a_log_file.log", mode='a')
    sct.log.info("I log to stdout and to a file")
    sct.remove_handler(file_handler)
    sct.log.info("I log to stdout only")

```
## Default configuration, and how to modify it
It is set so a log.info call is like a plain print:
* Default level=INFO
* Default format=%(message)s 
* Default handler stdout

Level and format can be set in your `~/.sctrc`

For example a developer will typically want a DEBUG level with a bit more information about the log  

```bash
export SCT_LOG_FORMAT='%(filename)-20s:%(lineno)05d %(asctime)s - %(levelname)s - %(message)s'
export SCT_LOG_LEVEL='DEBUG'
```


