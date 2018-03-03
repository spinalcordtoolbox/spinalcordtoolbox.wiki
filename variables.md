# Standard names for flags, variables and classes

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
path_data        string     /users/john/data/  (use function: sct.slash_at_the_end(poufpouf, 1)
file_data        string     my_file
ext_data         string     nii.gz
path_tmp         string     temp path
path_cwd         string     path to current working directory
fname_data       string     /users/john/data/my_file.nii.gz
ftmp_data        string     temporary file name with extension that is updated within the code. E.g.: data.nii --> data_crop.nii --> data_crop_sub.nii
im               object     msct_image object
data             array      numpy array containing data
remove_tmp_file  int        defined by flag -r
~~~

In general, add suffix (not prefix) to standard variable names. For example:
~~~
path_input
path_seg
path_output
im_input
im_seg
im_label
~~~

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