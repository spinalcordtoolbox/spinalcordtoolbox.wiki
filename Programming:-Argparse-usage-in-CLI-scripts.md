# Argparse usage

This page contains notes on how SCT uses the `argparse` library in its CLI scripts.

1. [SCT's subclassed `ArgumentParser`](#scts-subclassed-argumentparser)
2. [Single dash for arguments](#single-dash-for-arguments)
3. [Common argument names](#common-argument-names)
4. [Metavar vs. type](#metavar-vs-type)
5. [Custom argument groups](#argument-groups)
6. [Integer (0/1) options vs. `action="store_true"`](#integer-01-options-vs-actionstore_true)
7. [Delimiting for list arguments](#delimiting-for-list-arguments)

----

### SCT's subclassed `ArgumentParser`

SCT uses a few unique settings when we initialize our parser. To ensure they are universally applied, we have grouped these settings into [`SCTArgumentParser`](https://github.com/neuropoly/spinalcordtoolbox/blob/9dec9dfd0d37c64c337008c30d0a301a422cf230/spinalcordtoolbox/utils/shell.py#L102-L140), which is a subclass of `argparse.ArgumentParser` with numerous utilities and overrides to default functionality. 

Below are descriptions of the changes included in `SCTArgumentParser`:

#### Common Argument Groups

Alongside the standard `parser.add_argument_group` method for adding custom argument groups, `SCTArgumentParser` has three built in "common" argument groups which you can use a baseline:

* `MANDATORY`: Accessed with `mandatory = parser.mandatory_arggroup`, this group should contain any and all arguments which are required by the CLI command to be run. To enforce this, `mandatory.add_argument(...)` will automatically set `required=True` for you; no need to specify it each time!
* `OPTIONAL`: Accessed with `mandatory = parser.optional_arggroup`, this group should contain any arguments which will change the results of the CLI's run, but are not strictly required. A good example of this is a user-specified image mask; usually not required, but its inclusion can greatly impact the result of the corresponding analysis.
* `MISC`: Accessed with `misc = parser.misc_arggroup`, this group should contain any arguments will only impact how the results are reported or saved. A good example designating where output should be placed; this won't (or at least, shouldn't) affect how the tool is run, just where it dumps its results too.

Of course, you can still add other argument groups as usual; this may be warranted for arguments which are closely associated with one another. See [`sct_compute_mstat.py`](https://github.com/spinalcordtoolbox/spinalcordtoolbox/blob/192c518c829a7d8ea7764a63c4b46748ff2ed836/spinalcordtoolbox/scripts/sct_compute_mtsat.py#L48) for a great example of when this would be warranted.

#### Common Arguments

Many arguments (such as `-h` and `-v`) are near universally present and allow for shared functionality across all CLI commands (in our example, enabling the "help" and "logging verbosity" respectively). To ensure they are always formatted and presented in the same way across all CLI interfaces, a number of utility functions are available to automatically add them into the ArgumentParser when desired:

* `add_common_args`: Adds the aforementioned `-h` and `-v` arguments to the parser, with standardized options and help text.
* `add_tempfile_args`: Adds the `-r` flag, which allows the user to request that temporary files be removed after the tool completes its run.

By default, all functions above add their functionality to a built-in argument group; if you prefer they add their arguments elsewhere, you may provide the function with the argument group you want instead.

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
             " viewer: Semi-automatic detection using manual selection of a few points with"
             "an interactive viewer followed by regularization.\n"
             " file: Use an existing centerline (use with flag -file_centerline)",
    )
```

##### `add_help=None`

This workaround is necessary because we're forced to use [manual argument groups](#argument-groups). Use the `add_common_args()` utility to add this back in a standardized manner. 

```python
    parser = SCTArgumentParser(...)

    ...

    parser.add_common_args()
```

##### `prog=os.path.basename(__file__).strip(".py")`

When users call our CLI scripts, they omit the `.py`. For example, `sct_warp_template.py` is called using `sct_warp_template`. 

This setting fixes the usage in the argparse help output so that the `.py` is properly omitted.

----

### Single dash for arguments:

We follow the following convention based on the [discussion here](https://github.com/neuropoly/spinalcordtoolbox/pull/2658#discussion_r413459855):

- Use **single dash**:
```python
    mandatory = parser.mandatory_arggroup
    mandatory.add_argument(
        '-i',
        metavar=metavar.image,
        help='Input image #1'
    )
```

----

### Common Argument Names

N.B. Rule: use "-" instead of "_" for separating words. E.g.: -init-mask
~~~
FILES:
  -i               input image data
  -s               segmentation file
  -l               labels file
  -w               file for warping field
  -m               mask file
  -point           file containing a point
  -bvec            bvecs file
  -bval            bvals file
  -vertfile        vertebral labeling file. Default: label/template/MNI-Poly-AMU_level.nii.gz 
  -o               output file (to specify output folder, use -ofolder)
FOLDERS:
  -f               Folder used as input for processing, e.g. registered template.
  -ofolder         output folder
  -t               Path to template (default: $SCT_DIR/data/PAM50)
PARAMS:
  -p <str>         process for something (e.g., csa, centerline, etc.)
  -pad <int,int,int>   padding
  -smooth <float> or <float,float,float> sigma of smoothing function.
  -x {nn,linear,spline}  interpolation method.
  -vert int:int    vertebral level. 
  -z int:int       slice number
  -thr             threshold
  -log <bin>       generate log file
  -c {t1,t2}       contrast type
  -coord <int,int,int>   coordinates
  -param [list: ',']   parameters for something. E.g.: param1=x,param2=y
  -qc              The path where the quality control generated content will be saved
~~~

----

### Metavar vs. type

Each `add_argument` statement has 2 parameters for specifying type:

* `type`: Specifies a function to perform typecasting on whatever value is passed (all argument values start out as `str`).
* `metavar`: Text to be shown when `<sct_function> --help` is displayed. We have a class containing strings called `Metavar`, which helps keep `metavar` usage consistent and easy to update.

```python
class Metavar(Enum):
    """
    This class is used to display intuitive input types via the metavar field of argparse
    """
    file = "<file>"
    str = "<str>"
    folder = "<folder>"
    int = "<int>"
    list = "<list>"
    float = "<float>"

    def __str__(self):
        return self.value
```

Example: Specifying `metavar=Metavar.str` will format the 'help' like this:

```
  -o <str>              Name of the output NIFTI image.
```

----

### Argument groups

Because we use a dash for all of our arguments, `argparse` thinks we want _all_ of our arguments to be optional, even if we set `required=True`. This is a known quirk of `argparse`, and is discussed further in [this PR comment thread](https://github.com/neuropoly/spinalcordtoolbox/pull/2819#discussion_r476115503).

This means we have to manually group arguments explicit argument groups, rather than letting `argparse` do it for us. See [this StackOverflow discussion](https://stackoverflow.com/questions/24180527/argparse-required-arguments-listed-under-optional-arguments) for more details.

Some examples of this, using the standard groups built into SCTArgumentParser, can be found below:

```python
    mandatory = parser.mandatory_arggroup
    mandatory.add_argument(
        '-i',
        help="Input image. Example: `t1.nii.gz`",
        metavar=Metavar.file
    )

    optional = parser.optional_arggroup
    optional.add_argument(
        '-m',
        help="Imaging mask file. Example: `t1_mask.nii.gz`",
        metavar=Metavar.file
    )

    misc = parser.misc_arggroup
    misc.add_argument(
        '-o',
        action="help",
        default='t1_out.nii.gz',
        help="Name of the output file (with an extension).",
        metavar=Metavar.file
    )
```

----

### Integer (0/1) options vs. `action="store_true"`

[`action="store_true"`](https://docs.python.org/3/library/argparse.html#action) is a common way of handling options (on/off arguments) in argparse. When this is set, an argument's value will default to `False`, but become `True` when the argument is passed.

In many cases, this imposes constraints and makes an argument less usable. For example, if the default for an argument is typically `True`, then you must instead use `action="store_false"`. This can be awkward, as you provide the argument to turn _off_ behavior, which may not be intituitive.

Instead, SCT uses integer values to explicitly set behavior. For example:

```python
    optional.add_argument(
        '-normalize',
        metavar=Metavar.int,
        type=int,
        choices=[0, 1],
        default=1,
        help="Normalize the metrics relative to the PAM50 dataset. 1 = Yes, 0 = No."
    )
```

----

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

This works OK, but prevents us from using some of the built-in features of `argparse`. For example, if we want to limit the number of arguments to exactly 2, we can't use `nargs=2` with this `type=list_type` work-around. 

**Note:** [Issue #3605](https://github.com/neuropoly/spinalcordtoolbox/issues/3065) was created to switch to space delimiting. Please revise this section of the internal dev docs when that issue has been addressed.