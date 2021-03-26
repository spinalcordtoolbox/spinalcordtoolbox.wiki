# Argparse usage

This page contains notes on how SCT uses the `argparse` library in its CLI scripts.

1. [SCT's subclassed `ArgumentParser`](#scts-subclassed-argumentparser)
2. [Single dash for arguments](#single-dash-for-arguments)
3. [Typical argument names across all of our scripts](#typical-argument-names-across-all-of-our-scripts)
4. [Metavar vs. type](#metavar-vs-type)
5. [Custom argument groups](#argument-groups)
6. [Integer (0/1) options vs. `action="store_true"`](#integer-01-options-vs-actionstore_true)
7. [Delimiting for list arguments](#delimiting-for-list-arguments)

----

### SCT's subclassed `ArgumentParser`

SCT uses a few unique settings when we initialize our parser. So, we have grouped these settings into [`SCTArgumentParser`](https://github.com/neuropoly/spinalcordtoolbox/blob/9dec9dfd0d37c64c337008c30d0a301a422cf230/spinalcordtoolbox/utils/shell.py#L102-L140), which subclasses `argparse.ArgumentParser` and overrides some of the default parameter values. 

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

```python
    # This needs to be re-added to the OPTIONAL argument group
    optional.add_argument(
        "-h",
        "--help",
        action="help",
        help="show this help message and exit"
    )
```

##### `prog=os.path.basename(__file__).strip(".py")`

When users call our CLI scripts, they omit the `.py`. For example, `sct_warp_template.py` is called using `sct_warp_template`. 

This setting fixes the usage in the argparse help output so that the `.py` is properly omitted.

----

### Single dash for arguments:

We follow the following convention based on the [discussion here](https://github.com/neuropoly/spinalcordtoolbox/pull/2658#discussion_r413459855):

- Use **single dash**:
```python
    parser.add_argument(
        '-i',
        metavar=metavar.image,
        help='Input image #1 (mandatory)',
        required=True
    )
```

----

### Typical argument names across all of our scripts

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
  -r {0,1}         remove temporary files.
  -v               Verbose. -v basic. -vv: extended (or used for debug).
  -h               help. Show this message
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

----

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

This works OK, but prevents us from using some of argparse's built-in features. For example, if we want to limit the number of arguments to exactly 2, we can't use `nargs=2` with this `type=list_type` work-around. 

**Note:** [Issue #3605](https://github.com/neuropoly/spinalcordtoolbox/issues/3065) was created to switch to space delimiting. Please revise this section of the internal dev docs when that issue has been addressed.