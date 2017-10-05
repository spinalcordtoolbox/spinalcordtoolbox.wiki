# Common variables, class and flags

## Variables

For iteration, use ```i``` followed by meaningful character. Example, if you loop across z, then call your iterative variable ```iz```.

~~~
path_data      string     /users/john/data/  (use function: sct.slash_at_the_end(poufpouf, 1)
file_data      string     my_file
ext_data       string     nii.gz
path_tmp       string     temp path
path_cwd       string     path to current working directory
fname_data     string     /users/john/data/my_file.nii.gz
ftmp_data      string     temporary file name with extension that is updated within the code. E.g.: data.nii --> data_crop.nii --> data_crop_sub.nii
im             object     msct_image object
data           array      numpy array containing data
~~~

Add suffix (not prefix) to these keywords. Examples:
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