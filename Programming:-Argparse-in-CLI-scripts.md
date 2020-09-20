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