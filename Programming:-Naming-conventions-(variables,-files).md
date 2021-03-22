## Variables

For iteration, use ```i``` followed by meaningful character. Example, if you loop across z, then call your iterative variable ```iz```.

~~~
path_data        string     path to directory, e.g.: /users/john/data/
file_data        string     my_file
ext_data         string     nii.gz
fname_data       string     path+file+ext. E.g.: /users/john/data/my_file.nii.gz
ftmp_data        string     temporary file name with extension that is updated within the code. E.g.: data.nii --> data_crop.nii --> data_crop_sub.nii
im               object     msct_image.Image() object
nii[_x]          object     nibabel image object, containing data x. Eg: nii_phase, nii_segmentation, etc.
data[_x]         array      numpy array containing data x.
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

### Bash variables

Bash variables are preferred to be written this way: `$foo` rather than this way: `${foo}`. 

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