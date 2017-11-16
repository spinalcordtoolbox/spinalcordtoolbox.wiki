## common flags 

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
