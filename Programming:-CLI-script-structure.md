# CLI scripts

Each CLI script follows a specific structure containing the following components:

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
#
# Segmentation of the spinal cord using convolutional neural networks
#
# Copyright (c) 2019 Polytechnique Montreal <www.neuro.polymtl.ca>
# License: see the file LICENSE
```

----

### 2. Imports

Imports should be grouped by type into one of 3 categories. Each import should also be a separate line.

```python
# Standard library imports
import os
import sys
import argparse
from typing import Sequence

# Third party imports
import numpy as np
import nibabel as nib

# Location application/library specific imports
from spinalcordtoolbox.utils import Metavar, SmartFormatter, ActionCreateFolder, set_loglevel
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

A function that runs a number of CLI initialization steps related to `logging` and emitting status messages. 

##### `main(sys.argv[1:])` 

Command-line arguments are explicitly passed to main, rather than implicitly parsed through `argparse`. This allows `main` to be called by other functions, too, which is used extensively in our test suite.

----

### 4. `main()` function

The main function itself can be broken up into a number of subsections:

#### 4.1 Standardized introductory steps

This is what a standard opening looks like for `main()` functions in SCT CLI scripts:

```python
# Located directly above the `if __name__ == "__main__"` block
def main(argv: Sequence[str]):
    parser = get_parser()
    arguments = parser.parse_args(argv)
    verbose = arguments.v
    set_loglevel(verbose=verbose)
    param = Param()  # Note: Not all SCT scripts have or need this, but it is commonly used

    # Other functionality follows...
```

##### → `def main(argv: Sequence[str]):`

Each script's `main()` function takes in a list of unparsed arguments. This allows each CLI script to also be called programmatically, which is important when writing [tests for CLI scripts](https://github.com/neuropoly/spinalcordtoolbox/wiki/Programming%3A-Tests#functional-tests-pytest).

##### → `parser = get_parser()`

By convention, each script has a function called `get_parser` which creates an argument parser object.

##### → `set_loglevel(verbose=verbose)`

The global logging level is set here using the `-v` argument. The `set_loglevel` function from the `spinalcordtoolbox.utils` module maps verbosity values (i.e. 0/1/2) to corresponding logging levels (`"WARNING", "INFO", "DEBUG"`).

Note that `verbose` is also used beyond API logging; the 0/1/2 values are also often passed as-is to functions such as `printv` and `display_viewer_syntax`.

##### → `param = Param()`

Some SCT scripts use a `Param` object to store default values, and to group and pass parameters needed for specific image processing operations.

#### 4.2 Argument -> variable assignment

Once arguments are parsed by the `ArgumentParser`, they are then are converted into more descriptively-named variables. In this step, sometimes there will be further parsing, too. For example:

```python
fname_in = os.path.abspath(arguments.i)
```

#### 4.3 Loading data files

Next, we take any input filepaths and convert them into `Image` objects:

```python
im_in = os.path.abspath(fname_in)
```

#### 4.4 Image processing

Once all of the input data has been converted to `Image` objects, we can then import API functions from the `spinalcordtoolbox` package, and use them to process the `Image` objects:

```
from spinalcordtoolbox.image import concat_data # Imported at the top of the script

im_out = concat_data(im_in, axis=3)
```

SCT recommends organizing code into discrete API functions, rather than keeping the processing logic in the CLI script itself. This way, API functionality can be reused between multiple different CLI scripts.

For more information about the separation of layers, refer to the [API code vs. CLI code](https://github.com/neuropoly/spinalcordtoolbox/wiki/Programming%3A-API-code-vs-CLI-code) Wiki page.

#### 4.5 Output handling

Now that you have your output `Image` file, the only things left to do are to save the image, then output the path to the image using the `display_viewer_syntax` function. For example:

```python
    im_out.save(fname_out, dtype=output_type, verbose=verbose)
    display_viewer_syntax([fname_out], verbose=verbose)
```

The purpose of the `display_viewer_syntax` function is to display some handy commands that allow the user to open any output files in their image viewer of choice. For example:

![image](https://user-images.githubusercontent.com/16181459/189959788-33b44817-15a9-4478-9527-fb471339dfb2.png)

----

### 5. `get_parser()`

`get_parser()` is a function used to set up an `ArgumentParser` object for parsing CLI arguments. It's typically structured like this:

```python
def get_parser():
    parser = SCTArgumentParser(
        description="Lorum ipsum."
    )
 
    # Arguments which the program needs to be run, and cannot function without
    mandatory = parser.mandatory_arggroup
    mandatory.add_argument(...)

    # Arguments which change how the tool works, but are not required (i.e. they have default values)
    optional = parser.optional_arggroup
    optional.add_argument(...)

    # Arguments which don't effect how the tool runs, but instead how things are reported to the user. Verbosity `-v` is a good example.
    misc = parser.misc_arggroup
    misc.add_argument(...)

    return parser
```

Please refer to the [Argparse-usage-in-CLI-scripts](https://github.com/neuropoly/spinalcordtoolbox/wiki/Programming%3A-Argparse-usage-in-CLI-scripts) page for detailed notes on how to set up the parser.