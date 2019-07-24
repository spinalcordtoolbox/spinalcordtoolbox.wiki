# Usage, flags, variables and classes

## Usage

Please use Python's argparse. If you need to reformat the usage text in order to display a list of items within certain flags, use `formatter_class=argparse.RawDescriptionHelpFormatter`. When you do so, please make sure to **add return carriage before reaching 100 characters**. This is the establish minimum Terminal width when using SCT. 

## Flags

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
  -v {0,1,2}       Verbose. 0: nothing. 1: basic. 2: extended (or used for debug).
  -h               help. Show this message
  -qc              The path where the quality control generated content will be saved
~~~

## Variables

For iteration, use ```i``` followed by meaningful character. Example, if you loop across z, then call your iterative variable ```iz```.

~~~
dir_data         string     absolute directory, e.g.: /users/john/data/ (tips: use function: sct.slash_at_the_end(poufpouf, 1)
file_data        string     my_file
ext_data         string     nii.gz
dir_tmp          string     temp directory (also absolute)
dir_cwd          string     current working directory (absolute)
fname_data       string     absolute dir+file+ext. E.g.: /users/john/data/my_file.nii.gz
ftmp_data        string     temporary file name with extension that is updated within the code. E.g.: data.nii --> data_crop.nii --> data_crop_sub.nii
im               object     msct_image.Image() object
nii              object     nibabel image object
data             array      numpy array containing data
remove_tmp_file  int        defined by flag -r
~~~

In general, add suffix (not prefix) to standard variable names. For example:
~~~
dir_input
dir_seg
dir_output
im_input
im_seg
im_label
~~~

### Bash variables

Bash variables are prefered to be written this way: `$foo` rather than this way: `${foo}`. 

The second option is useful when appending some text after the variable is needed, for instance: `${foo}_test_1`

## Anatomical vocabulary

Intervertebral disc (not disk).

## Classes

```python
class Param:
    def __init__(self):
        self.debug = 0
        self.remove_tmp_files = 1
        self.verbose = 1
```

## If-Statements

On bash there are different ways to write if statements, with single square brackets or with double square brackets. 

The preferred way to do it is with double square brackets. See the example below.
```
 foo="yes"
 if [[ $foo ]]; then
 
 fi
```