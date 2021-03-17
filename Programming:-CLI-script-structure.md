# CLI scripts

The main feature of SCT is its CLI scripts, which are command-line tools built on top of other modules within the `spinalcordtoolbox` Python package. Scripts are located in the `spinalcordtoolbox/scripts` directory. When SCT is installed to a user's system, a command is created for each script so that it can be called by name from the command-line.

> _As an example, `spinalcordtoolbox/scripts/sct_deepseg.py` is a command-line tool for deep-learning based segmentation. It is built on top of Python functions from the corresponding `spinalcordtoolbox/deepseg/` module. The `sct_deepseg.py` script can be called from the command-line using the `sct_deepseg` command._

Each CLI script follows a specific structure, and contains the following components:

1. [Setup, description, and attribution](#1-setup-description-and-attribution)
2. [Imports](#2-imports)
3. [`if __name__ == "__main__"` block](#3-if-__name__--__main__-block)
4. [`main()` function](#4-main-function)
5. [`get_parser()`: Argparse setup](#5-get_parser)

----

### 1. Setup, description, and attribution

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

----

### 2. Imports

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

----

### 3. `if __name__ == "__main__"` block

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

----

### 4. `main()` function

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

----

### 5. `get_parser()`

`get_parser()` is a function used to set up an `ArgumentParser` object for parsing CLI arguments. Please refer to the [Argparse-usage-in-CLI-scripts](https://github.com/neuropoly/spinalcordtoolbox/wiki/Programming%3A-Argparse-usage-in-CLI-scripts) page for detailed notes on how to set up the parser.