# Programming rules

Please follow the PEP8 rules defined here: http://legacy.python.org/dev/peps/pep-0008/

## Code rules

### Maximum Line Length

- In the code: 120 characters (even though PEP8 suggests 80).
- For the user (e.g. in usage()): 100 characters.

## File names

### Prefix

- File prefix for users function: ``sct_`` (e.g., sct_register_multimodal.py)
- File prefix for internal use: ``isct_`` (e.g., isct_utils.py)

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