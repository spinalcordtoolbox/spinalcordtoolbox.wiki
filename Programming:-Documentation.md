# Building the documentation

SCT uses Sphinx to build its documentation, and ReadTheDocs to host the documentation. When you create a pull request, the documentation will be automatically built and displayed in GitHub's PR UI every time you push to that branch. This is done to ensure no new warnings or errors are added due to documentation changes.

You can also locally build the docs. To do this, you will need to install a few additional dependencies:

```
pip install sphinx sphinx_rtd_theme sphinxcontrib.programoutput recommonmark
```

Then, you can move to the documentation directory and run build commands.

```bash
cd documentation
# `make clean` removes previous builds, `make html` builds the docs, so combine for ease
make clean html
```

# Documentation for SCT's CLI scripts

### Overview

SCT provides step-by-step usage examples for its CLI scripts. These can be found in the [Tutorials](https://spinalcordtoolbox.com/en/stable/user_section/tutorials.html) section of the rendered documentation. Be sure to update these tutorials alongside any breaking changes to the functionality of scripts.

SCT also uses `argparse` to document its scripts. Calling `<sct_script> -h` will bring up the help description for that script. These help descriptions are also displayed verbatim on the [Command-line Tools](https://spinalcordtoolbox.com/en/stable/user_section/command-line.html) page of the documentation. This is done using the `sphinxcontrib.programoutput` package. 

Updating the text of help descriptions should be fairly straightforward. However, if you are adding new arguments or changing argparse functionality, you should refer to the [Argparse conventions](https://github.com/neuropoly/spinalcordtoolbox/wiki/Programming:-CLI-script-conventions-(structure,-argparse)#argparse-conventions) Wiki section.

### Argparse initialization

SCT uses a few unique settings when we initialize the parser. For an example, here is the parser for `sct_warp_template.py`:

```python
    parser = argparse.ArgumentParser(
        description="This function warps the template and all atlases to a destination image.",
        formatter_class=SmartFormatter,
        add_help=None,
        prog=os.path.basename(__file__).strip(".py")
    )
```

##### `SmartFormatter`

This is a custom formatter class which combines functionality from two of argparse's built-in formatters: [`RawTextHelpFormatter`](https://docs.python.org/3/library/argparse.html#argparse.RawTextHelpFormatter) and [`ArgumentDefaultsHelpFormatter`](https://docs.python.org/3/library/argparse.html#argparse.ArgumentDefaultsHelpFormatter)

##### `add_help=None`

This workaround is necessary because we're forced to use [manual argument groups](https://github.com/neuropoly/spinalcordtoolbox/wiki/Programming:-Argparse-in-CLI-scripts#argument-groups). By specifying this, we can later manually add the help to the `OPTIONAL` argument group as follows:

```python
    optional = parser.add_argument_group("\nOPTIONAL ARGUMENTS")
    optional.add_argument(
        "-h",
        "--help",
        action="help",
        help="Show this help message and exit."
    )
```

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

# Documentation for SCT's Python API

SCT automatically generates API function descriptions using docstrings and Sphinx's `automodule` functionality, which is rendered on the [Python API](https://spinalcordtoolbox.com/en/stable/dev_section/api.html) page of the documentation.

As SCT's Python API is not stable (or even accessible to users), filling in these docstrings has not been a high priority. 

> **TODO:** Write guidelines for docstring best practices. 