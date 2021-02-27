# CLI scripts

SCT's scripts are command-line tools built on top of other modules within the `spinalcordtoolbox` Python package. They are located in the `spinalcordtoolbox/scripts` directory. When SCT is installed to a user's system, a command is created for each script so that it can be called by name from the command-line.

> _As an example, `spinalcordtoolbox/scripts/sct_deepseg.py` is a command-line tool for deep-learning based segmentation. It is built on top of Python functions within the corresponding `spinalcordtoolbox/deepseg/` module. The `sct_deepseg.py` script can be called from the command-line using the `sct_deepseg` command._

Each CLI script follows a specific structure, and contains the following components:

1. [Setup, description, and attribution](#1-setup-description-and-attribution)
2. [Imports](#2-imports)
3. [`if __name__ == "__main__"` block](#3-if-__name__--__main__-block)
4. [`main()` function](#4-main-function)
5. [`get_parser()`: Argparse conventions](#5-get_parser)

## 1. Setup, description, and attribution

At the very top of the file, we use a commented section to describe the script and provide attribution.

```python
#!/usr/bin/env python
# -*- coding: utf-8
#
# Segmentation of the spinal cord using convolutional neural networks
#
# Copyright (c) 2019 Polytechnique Montreal <www.neuro.polymtl.ca>
# Authors: Bob Dylan
#
# About the license: see the file LICENSE.TXT
```

## 2. Imports

Imports should be grouped by type into one of 3 categories. Each import should also be a separate line.

```python
# Standard library imports
import os
import sys
import argparse

# Third party imports
import numpy as np
import nibabel as nib

# Location application/library specific imports
from spinalcordtoolbox.utils import Metavar, SmartFormatter, ActionCreateFolder
from spinalcordtoolbox.image import Image
```

For standard libraries, DO NOT use, for example, `from package import function` (because of redundant cyclic import in python call). Instead, use `import package` or `import package as pkg`, then use `pkg.path` in code.

## 3. `if __name__ == "__main__"` block

This is located at the very bottom of the file, and should stay minimal, as follows:

```python
if __name__ == '__main__':
    init_sct()
    main(sys.argv[1:])
```

##### `init_sct` 

A function that runs a number of CLI initialization steps related to `logging`, `Sentry`, and emitting status messages. 

##### `main(sys.argv[1:])` 

Command-line arguments are explicitly passed to main, rather than implicitly parsed through `argparse`. This allows `main` to be called by other functions, too, which is used extensively in our test suite.

## 4. `main()` function

```python
# Located directly above the `if __name__ == "__main__"` block
def main(argv=None):
    parser = get_parser()
    arguments = parser.parse_args(argv if argv else ['--help'])
    verbose = arguments.v
    set_global_loglevel(verbose=verbose)
    param = Param()  # Note: Not all SCT scripts have or need this, but it is commonly used

    # Other functionality follows...
```

##### `def main(argv=None):`

Each script's `main()` function takes in a list of unparsed arguments. This allows each CLI script to also be called programmatically, which is important when writing [tests for CLI scripts](https://github.com/neuropoly/spinalcordtoolbox/wiki/Programming%3A-Tests#functional-tests-pytest).

##### `parser = get_parser()`

By convention, each script has a function called `get_parser` which creates an argument parser object. (Guidelines for argument parsing are provided in the [**`get_parser()`**](#5-get_parser) section.) 

##### `set_global_loglevel(verbose=verbose)`

The global logging level is set here using the `-v` argument. The `set_global_loglevel` function maps verbosity values (e.g. 0/1/2 or True/False) to corresponding logging levels (`"WARNING", "INFO", "DEBUG"`).

##### `param = Param()`

Some SCT scripts use a `Param` object to store default values, and to group and pass parameters needed for specific image processing operations.

##### Other functionality

The remainder of `main()` then uses the arguments to performing file I/O, image processing, etc.

## 5. `get_parser()`

`get_parser()` is a function used to set up an `ArgumentParser` object for parsing CLI arguments. Please refer to the conventions below when setting up your parser:

### SCT's subclassed `ArgumentParser`

SCT uses a few unique settings when we initialize our parser. So, we have grouped these settings into [`SCTArgumentParser`](https://github.com/neuropoly/spinalcordtoolbox/blob/9dec9dfd0d37c64c337008c30d0a301a422cf230/spinalcordtoolbox/utils/shell.py#L102-L140), which subclasses `argparse.ArgumentParser` and overrides the default values for configuration parameters. 

Below are descriptions of the changes included in `SCTArgumentParser`:

##### `SmartFormatter`

This is a custom formatter class which combines functionality from two of argparse's built-in formatters: [`ArgumentDefaultsHelpFormatter`](https://docs.python.org/3/library/argparse.html#argparse.ArgumentDefaultsHelpFormatter) and [`RawTextHelpFormatter`](https://docs.python.org/3/library/argparse.html#argparse.RawTextHelpFormatter).

* `ArgumentsDefaultsHelpFormatter` appends an argument's default value to the end of the help description.
* `RawTextHelpFormatter` enables the use of the "`R|`" prefix which lets `\n` characters be used as follows:

```python
    optional.add_argument(
        '-centerline',
        choices=('svm', 'cnn', 'viewer', 'file'),
        default='svm'
        help="R|Method used for extracting the centerline:\n"
             " svm: Automatic detection using Support Vector Machine algorithm.\n"
             " cnn: Automatic detection using Convolutional Neural Network.\n"
             " viewer: Semi-automatic detection using manual selection of a few points with an interactive viewer "
             "followed by regularization.\n"
             " file: Use an existing centerline (use with flag -file_centerline)",
    )
```

##### `add_help=None`

This workaround is necessary because we're forced to use [manual argument groups](#argument-groups). By specifying this, we can later manually add the help to the `OPTIONAL` argument group. If we instead left `add_help` as default, then `-h` would show up in its own argument group, rather than with the `OPTIONAL` argument group.

##### `prog=os.path.basename(__file__).strip(".py")`

When users call our CLI scripts, they omit the `.py`. For example, `sct_warp_template.py` is called using `sct_warp_template`. 

This setting fixes the usage in the argparse help output so that the `.py` is properly omitted.

### Dash for Flags

We follow the following convention based on the [discussion here](https://github.com/neuropoly/spinalcordtoolbox/pull/2658#discussion_r413459855):

- Use **single dash** on string flags:
```python
    parser.add_argument(
        '-i',
        metavar='IMAGE',
        help='Input image #1 (mandatory)',
        required=True
    )
```

### Argument groups

Because we use a dash for all of our arguments, `argparse` thinks we want _all_ of our arguments to be optional, even when we set `required=True`. This is a known quirk of argparse, and is discussed further in [this PR comment thread](https://github.com/neuropoly/spinalcordtoolbox/pull/2819#discussion_r476115503).

This means we have to manually group arguments into `MANDATORY` and `OPTIONAL` argument groups, rather than let `argparse` do it for us. See [this StackOverflow discussion](https://stackoverflow.com/questions/24180527/argparse-required-arguments-listed-under-optional-arguments) for more details.

```python
    mandatory = parser.add_argument_group("\nMANDATORY ARGUMENTS")
    mandatory.add_argument(
        '-i',
        required=True,
        help="Input image. Example: t1.nii.gz",
        metavar=Metavar.file,
    )

    optional = parser.add_argument_group("\nOPTIONAL ARGUMENTS")
    optional.add_argument(
        '-h',
        '--help',
        action="help",
        help="Show this help message and exit."
    )
```

### Typical argument names across all of our scripts

Please see the [Flags section](https://github.com/neuropoly/spinalcordtoolbox/wiki/Programming%3A-Variables#flags) on the Variables Wiki page for examples of names used across many scripts. Please adhere to this to keep names consistent between scripts.

### Integer (0/1) options vs. `action="store_true"`

[`action="store_true"`](https://docs.python.org/3/library/argparse.html#action) is a common way of handling options (on/off arguments) in argparse. When this is set, an argument's value will default to `False`, but become `True` when the argument is passed.

In many cases, this imposes constraints and makes an argument less usable. For example, if the default for an argument is typically `True`, then you must instead use `action="store_false"`. This can be awkward, as you provide the argument to turn _off_ behavior, which may not be intituitive.

Instead, SCT uses integer values to explicitly set behavior. For example:

```python
    optional.add_argument(
        '-r',
        metavar=Metavar.int,
        type=int,
        choices=[0, 1],
        default=1,
        help="Remove temporary files. O = no, 1 = yes"
    )
```

### Delimiting for list arguments

Historically, SCT has used the `,` and `:` characters to delimit lists of arguments. For example, a list of coordinates may be written as `-coord x1,y1,y1,z1:x2,y2,y2,z2` and a list of label values might be formatted as `-labels v1,v2,v3`. `argparse`, however, does not support arbitrary delimiting, and instead uses space-delimiting for lists of argument values (e.g. `-labels v1 v2 v3`).

So, in order to provide backwards compatibility, a factory function was created called `list_type`. It returns a type function that parses a string as a typed list. See the example usage below:

```python
    func_group.add_argument(
        '-keep',
        metavar=Metavar.list,
        type=list_type(',', int),
        help="Keep labels of specific value (specified here) from reference image."
    )
```

This works OK, but prevents us from using some of argparse's built-in features. For example, if we want to limit the number of arguments to exactly 2, we can't use `nargs=2` with this `type=list_type` work-around. 

**Note:** [Issue #3605](https://github.com/neuropoly/spinalcordtoolbox/issues/3065) was created to switch to space delimiting. Please revise this section of the internal dev docs when that issue has been addressed.