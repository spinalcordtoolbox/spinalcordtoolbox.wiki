## common flags 

~~~
FILES:
  -i <data>        input data
  -s or -seg       segmentation file
  -bvec            bvecs file
  -bval            bvals file
  -w <warp>        file for warping field
  -l <labels>      labels
  -m <mask>        mask file
  -o <output>      output file
FOLDERS:
  -ofolder         output folder
PARAMS:
  -x {nn,linear,spline}  interpolation method.
  -p [list: ',']   parameters for something. E.g.: param1=x,param2=y
  -r {0,1}         remove temporary files.
  -t <path_template>  Path to template.
  -v {0,1,2}       Verbose. 0: nothing. 1: basic. 2: extended (or used for debug).
  -h               help. Show this message
~~~
