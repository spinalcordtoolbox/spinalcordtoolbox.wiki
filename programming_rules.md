# Programming rules

- Please follow the [PEP8 rules](http://legacy.python.org/dev/peps/pep-0008/).
- [Variable names and flags](https://github.com/neuropoly/spinalcordtoolbox/wiki/programming_rules/variables)
- [Example of nice code](https://svn.enthought.com/enthought/browser/sandbox/docs/coding_standard.py)
- [Excellent coding rules and general git procedure](http://scikit-learn.org/stable/developers/index.html#git-repo)

## Code rules

### Maximum Line Length

- In the code: 120 characters (even though PEP8 suggests 80).
- For the user (e.g. in usage()): 100 characters.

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