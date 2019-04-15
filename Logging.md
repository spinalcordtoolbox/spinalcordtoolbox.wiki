### Code in command-line scripts (e.g. sct_propseg)
Should use `sct.printv`, which is a modified version of Python's print to deal with color. Example:
```python
import sct_utils as sct

sct.printv('Running segmentation, type='normal')
sct.printv('Finished! To view results, type: XYZ, type='info')
```

### Code in library's APIs (e.g. spinalcordtoolbox/resampling)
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
In the `main()`, logging level is updated by catching the verbose parameter `-v`. Example:
```python
verbose = int(arguments.get('-v'))
sct.init_sct(log_level=verbose, update=True)  # Update log level
```

### Dealing with exceptions (both in scripts and library)
```python
if something_right:
  # do something
elif something_wrong:
  raise ValueError('Something is wrong: XYZ')  # Replace with appropriate exception depending on the scenario
```