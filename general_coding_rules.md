### Modules
To import Python modules, use: 

```Python
import os
import numpy as np
````

Please **DO NOT** use this (because of redondant cyclic import in python call):
```Python
from os import path
````

To import sct_utils, use:
```Python
import sct_utils as sct
```

To import other modules from SCT, use:
```Python
import sct_convert.convert
```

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

