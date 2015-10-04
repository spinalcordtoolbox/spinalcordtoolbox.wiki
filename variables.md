# Common variables, class and flags

## Variables

For iteration, use ```i``` followed by meaningful character. Example, if you loop across z, then call your iterative variable ```iz```.

~~~
path_data      string     /users/john/data
file_data      string     my_file
ext_data       string     nii.gz
fname_data     string     /users/john/data/my_file.nii.gz
im             object     msct_image object
data           array      numpy array containing data
~~~

## Classes

```python
class param:
    def __init__(self):
        self.debug = 0
        self.remove_tmp_files = 1
        self.verbose = 1
```