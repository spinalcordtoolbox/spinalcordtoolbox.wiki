## Variables

For iteration, use ```i``` followed by meaningful character. Example, if you loop across z, then call your iterative variable ```iz```.

~~~
path_data        string     path to directory, e.g.: /users/john/data/
file_data        string     my_file
ext_data         string     nii.gz
fname_data       string     path+file+ext. E.g.: /users/john/data/my_file.nii.gz
ftmp_data        string     temporary file name with extension that is updated within the code. 
                            (E.g.: data.nii --> data_crop.nii --> data_crop_sub.nii)
im               object     msct_image.Image() object
nii[_x]          object     nibabel image object, containing data x. Eg: nii_phase, nii_segmentation, etc.
data[_x]         array      numpy array containing data x.
remove_tmp_file  int        defined by flag -r
~~~

In general, add a prefix to standard variable names. This makes lists of variables easier to parse when listed alphabetically (e.g. in a debugger). For example:
~~~
path_input
path_seg
path_output
im_input
im_seg
im_label
~~~

## File names

### Prefix

- File prefix for user function: ``sct_`` (e.g., sct_register_multimodal.py)
- File prefix for internal function: ``isct_`` (e.g., isct_register_straight_spinalcord_to_template.py)
- File prefix for modules: ``msct_`` (e.g., msct_utils.py)

### Use underscore to separate words

Use underscores. Don't use capitals. Example: 

* ``sct_split_data.m`` --> :-)
* `sctSplitData.m` --> :-(

### Attach "spinalcord"

If you have to write "spinal cord", attach it together. Example: 

* ``sct_straighten_spinalcord`` -->  :-)
* ``sct_straighten_spinal_cord`` --> :-(

### Put the verb before the object

* ``sct_register_slicewise.py`` --> :-)
* ``sct_slicewise_register.py`` --> :-(

### Be explicit

* ``sct_register_to_anat_slicewise.sh`` --> :-)
* ``sct_register.sh`` --> :-(

### Anatomical vocabulary

* Intervertebral disc (not disk).

## Classes

```python
class Param:
    def __init__(self):
        self.debug = 0
        self.remove_tmp_files = 1
        self.verbose = 1
```

