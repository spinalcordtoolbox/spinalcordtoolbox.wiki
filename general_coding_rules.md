### Modules
To import Python modules, use: 

```Python
from os import chdir, path
from numpy import mean, sqrt
````

To import sct_utils, use:
```Python
import sct_utils as sct
```

To import other modules from SCT, use:
```Python
from sct_convert import convert
```

### Calling another SCT function

Please DO NOT use sct.run('sct_xxx'). Instead, use:

~~~
sct_register_multimodal.main(args=['-i', 'template2anat.nii.gz',
                                   '-d', t2star_fname ,
                                   '-iseg', './label/template/PAM50_levels.nii.gz'
                                   '-dseg', t2star_sc_seg_fname,
                                   '-param', 'step=1,type=seg,algo=syn,metric=MeanSquares,iter=5:step=2,type=im,algo=slicereg,metric=MeanSquares,iter=5'])

sct_concat_transfo.main(args=['-w', 'warp_template2anat.nii.gz,{0}'.format(multimodal_warp_name),
                              '-d', t2star_fname,
                              '-o', total_warp_name])

~~~
N.B. Each element of the above list MUST be a string.

### script organization

- def get_parser
- main(param_default)
  - param = param_default
  - get user input --> param
  - call module my_function(param)
- my_function(param)
  - do stuff
- usage()
  - refer to param_default

### usage() & errors
- if user enters -h --> usage() without error
- if user enters no parameter --> usage() without error
- if user enters params that are wrong --> usage() with error.



### output files

