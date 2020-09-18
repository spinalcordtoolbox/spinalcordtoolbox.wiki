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
# Start of module
import logging
logger = logging.getLogger(__name__)

# Within code
logger.info("Running segmentation...")
logger.debug(f"Centerline fitting error is: {fitting_error}")
```

### How logging appears to users of SCT scripts

For each SCT script, the logging level is set using a single option as follows:

```python
    parser.add_argument(
        '-v',
        metavar=Metavar.int,
        type=int,
        choices=(0, 1),
        default=1,
        help="Enable verbose output. 0 = off, 1 = on.",
    )
```

This option converted into either `log_level=1` or `log_level=2` (`INFO` and `DEBUG` respectively), then passed to [`sct_utils.init_sct()`](https://github.com/neuropoly/spinalcordtoolbox/blob/bf3de687c20ac86717de3584296af1931e247784/scripts/sct_utils.py#L70-L72) when calling the `__main__` of each SCT script:

```python
if __name__ == '__main__':
    arguments = get_parser().parse_args()
    sct.init_sct(log_level=2 if arguments.v else 1)
    main(arguments)
```

This means that only two of the [available logging levels](https://docs.python.org/3/library/logging.html#logging-levels) are exposed to users. These two logging levels correspond to the following message verbosities:

| Log level |                  Messages shown                 |
|:---------:|:-----------------------------------------------:|
| `INFO`    | `CRITICAL`, `ERROR`, `WARNING`, `INFO`          |
| `DEBUG`   | `CRITICAL`, `ERROR`, `WARNING`, `INFO`, `DEBUG` |
