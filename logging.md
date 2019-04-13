

**Code in command-line scripts (e.g. sct_propseg)**
Should use `sct.printv`, which is a modified version of Python's print to deal with color. Example:
```python
import sct_utils as sct

sct.printv('Running segmentation, type='normal')
sct.printv('Finished! To view results, type: XYZ, type='info')
```

**Code in library's APIs (e.g. spinalcordtoolbox/resampling)**
Here we should **not** use printing, but logging instead. A logger is defined at the beginning of each library's file and later called in the code. Example:
```python
import logging
logger = logging.getLogger(__name__)

logging.info('Running segmentation')
logging.debug('Centerline fitting error is: {}'.format(fitting_error))
```
Formatting of logger is taken care of by [sct_utils.init_sct()](https://github.com/neuropoly/spinalcordtoolbox/blob/master/scripts/sct_utils.py#L67), which is launched when calling the `__main__` of each SCT script. Example:
```python
if __name__ == "__main__":
    sct.init_sct()
    main()
```
In the `main()`, logging level is updated by catching the verbose parameter `-v` and then running `sct.init_sct(log_level=verbose, update=True)`

**Dealing with exceptions (both in scripts and library)**
```python
if something_right:
  # do something
elif something_wrong:
  raise ValueError('Something is wrong: XYZ')  # Replace with appropriate exception depending on the scenario
```

The _logger_ for sct scripts is defined at the beginning of `sct_utils` function ([here](https://github.com/neuropoly/spinalcordtoolbox/blob/master/scripts/sct_utils.py#L47)). It is used to record information while the _handler_ decides where this information will be printed, it can be to stdout or sdterr with a `StreamHandler`, it can be a file with a `FileHandler`, or a web server with a `SocketHandler`, etc. If you have no handler activated, you will not get any logs. If many handlers are activated, you will get simultaneous logs to many devices. For more information on handler, see https://docs.python.org/2/library/logging.handlers.html.

In the code, you will see different places where the logs are sent to files. However, there is only one place where the logs are sent to stdout, and that is just under the `if __name__ == "__main__":` call. This is the only place where they should be. If you are developing a new tool and need to see the logs in, for example the python prompt, just call sct.start_stream_logger() once:
```python
>>> sct.start_stream_logger()
>>> sct_propseg.main(my_options)
>>> sct_image.main(my_options)
```
Please note that there is the function `sct_utils.init_sct()` that incorporates all typical initializations (logging, sentry, etc.), so please use it instead (see example below).

If you test the tool from a python script, just initiate the logger at the root of that script
```python
#!/usr/bin/env python
import sct_utils as sct

def my_new_sct_method()
    ret = sct_fun_stuff_to_your_spine()
    sct_moco.moco(ret)


sct.init_sct()
my_new_sct_method()
sct_other_things()

```


## Using the logger:

You can get the SCT logger from the `sct_utils` module:

* Typical usage in a class
```python
import sct_utils as sct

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
* Default handler=stdout

Level and format can be set in your `~/.sctrc`. A developer will typically want a DEBUG level with a bit more information about the log, so he could write in the `~/.sctrc` file:

```bash
export SCT_LOG_FORMAT='%(filename)-20s:%(lineno)05d %(asctime)s - %(levelname)s - %(message)s'
export SCT_LOG_LEVEL='DEBUG'
```


