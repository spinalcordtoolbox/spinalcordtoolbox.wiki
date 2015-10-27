## common flags 

~~~
FILES:
  -i               input data
  -s               segmentation file
  -l               labels
  -w               file for warping field
  -m               mask file
  -bvec            bvecs file
  -bval            bvals file
  -o               output file
FOLDERS:
  -ofolder         output folder
  -t               Path to template.
PARAMS:
  -x {nn,linear,spline}  interpolation method.
  -p [list: ',']   parameters for something. E.g.: param1=x,param2=y
  -r {0,1}         remove temporary files.
  -v {0,1,2}       Verbose. 0: nothing. 1: basic. 2: extended (or used for debug).
  -h               help. Show this message
~~~
