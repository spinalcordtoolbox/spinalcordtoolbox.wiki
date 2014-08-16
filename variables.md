# Common variables, class and flags

## example file
[sct_dmri_separate_b0_and_dwi](https://github.com/neuropoly/spinalcordtoolbox/blob/master/scripts/sct_dmri_separate_b0_and_dwi.py)

## Classes

```python
class param:
    def __init__(self):
        self.debug = 0
        self.remove_tmp_files = 1
        self.verbose = 1
```

## Usage & common flags 

```python
def usage():
    print """
"""+os.path.basename(__file__)+"""

Part of the Spinal Cord Toolbox <https://sourceforge.net/projects/spinalcordtoolbox>

DESCRIPTION
  Separate b=0 and DW images from diffusion dataset.

USAGE
  """+os.path.basename(__file__)+""" -i <dmri> -b <bvecs>

MANDATORY ARGUMENTS
  -i <dmri>        diffusion data
  -b <bvecs>       bvecs file

OPTIONAL ARGUMENTS
  -o <output>      output folder
  -v {0,1}         verbose. Default="""+str(param.verbose)+"""
  -r {0,1}         remove temporary files. Default="""+str(param.remove_tmp_files)+"""
  -h               help. Show this message

EXAMPLE
  """+os.path.basename(__file__)+""" -i dmri.nii.gz -b bvecs.txt -a 1\n"""

    #Exit Program
    sys.exit(2)
```

