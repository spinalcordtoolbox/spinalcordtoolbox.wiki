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
- cmd_register_template = 'sct_register_to_template -i ' + t2_fname + ' -s ' + t2_seg_fname + ' -l ' + landmarks_fname
- sct.run(cmd_register_template)
+ sct_register_to_template.main(['-i', t2_fname,
                                   '-s', t2_seg_fname,
                                   '-l', landmarks_fname])
~~~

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

