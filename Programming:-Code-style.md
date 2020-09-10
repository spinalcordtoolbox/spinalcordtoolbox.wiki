A couple of basic rules:
- SCT follows [PEP8](https://www.python.org/dev/peps/pep-0008/) style guidelines.
- Right margin is set to 120 chars

Convention for wrapping lines is illustrated below:

```python
from module import foo, bar, \
    baz, quux

long_expression = component_one + component_two + component_three + component_four + component_five + component_six

# for function definition, align with opening delimiter
def xyzzy(long_parameter_1,
          long_parameter_2):
    pass

# for calling a function, both conventions below are acceptable
xyzzy('long_string_constant1',
      'long_string_constant2')

xyzzy(
    'with',
    'hanging',
    'indent'
    )

attrs = [e.attr for e in
         items]

ingredients = [
    'green',
    'eggs',
    ]

if True:
    pass

try:
    pass
finally:
    pass
````

## CLI conventions

Below is a commented example script (called via CLI), which you can use as a reference for code convention in SCT.

Comments related to code convention start with double sharp: `##`

```python
#!/usr/bin/env python
# -*- coding: utf-8
#
# Segmentation of the spinal cord using convolutional neural networks
#
# Copyright (c) 2019 Polytechnique Montreal <www.neuro.polymtl.ca>
# Authors: Bob Dylan
#
# About the license: see the file LICENSE.TXT

from __future__ import division, absolute_import

## Imports should be grouped in the following order:
## - Standard library imports.
## - Related third party imports.
## - Local application/library specific imports.
## Each import should be in a separate line.
## For standard libraries, DO NOT import like this (because of redondant cyclic import in python call):
##   from os import path
import os
import sys
import argparse
import numpy as np

import nibabel as nib

from spinalcordtoolbox.utils import Metavar, SmartFormatter, ActionCreateFolder
from spinalcordtoolbox.image import Image

def get_parser():
    """Initialize the parser."""
    parser = argparse.ArgumentParser(
        description="Spinal Cord Segmentation using convolutional networks. Reference: Gros et al. Automatic "
                    "segmentation of the spinal cord and intramedullary multiple sclerosis lesions with convolutional "
                    "neural networks. Neuroimage. 2018 Oct 6;184:901-915. ",
        formatter_class=SmartFormatter,
        add_help=None,
        prog=os.path.basename(__file__).strip(".py"))
    mandatory = parser.add_argument_group("\nMANDATORY ARGUMENTS")
## Arguments should follow the order given at: https://docs.python.org/3.7/library/argparse.html?highlight=argparse#the-add-argument-method
    mandatory.add_argument(
## Single vs. Double quotes convention is described here: https://github.com/neuropoly/spinalcordtoolbox/wiki/Single-or-double-quotes
        '-i',
        nargs=+,
        required=True,
        help="Input image. Example: t1.nii.gz",
## We created custom Metavar class in spinalcordtoolbox.utils.Metavar. Please use it with (it gives a nice usage formatting):
        metavar=Metavar.file,
    )
    mandatory.add_argument(
        '-c',
        choices=('t1', 't2', 't2s', 'dwi'),
        required=True
        help="Type of image contrast.",
    )

## Skip a line when going to a new argument group (here, optional)
    optional = parser.add_argument_group("\nOPTIONAL ARGUMENTS")
    optional.add_argument(
        '-h',
        '--help',
        action='help',
        help="show this help message and exit"
    )
    optional.add_argument(
        '-centerline',
        choices=('svm', 'cnn', 'viewer', 'file'),
        default='svm'
## Here we use the prefix "R|" to indicate a special formatting, defined in spinalcordtoolbox.utils.SmartFormatter
        help="R|Method used for extracting the centerline:\n"
             " svm: Automatic detection using Support Vector Machine algorithm.\n"
             " cnn: Automatic detection using Convolutional Neural Network.\n"
             " viewer: Semi-automatic detection using manual selection of a few points with an interactive viewer "
             "followed by regularization.\n"
             " file: Use an existing centerline (use with flag -file_centerline)",
    )
    optional.add_argument(
        '-file_centerline',
        metavar=Metavar.str,
        help="Input centerline file (to use with flag -centerline file). Example: t2_centerline_manual.nii.gz",
    )
    optional.add_argument(
        '-brain',
        type=int,
        choices=(0, 1),
        help="Indicate if the input image contains brain sections (to speed up segmentation). This flag is only effective with '-centerline cnn'.",
    )
```