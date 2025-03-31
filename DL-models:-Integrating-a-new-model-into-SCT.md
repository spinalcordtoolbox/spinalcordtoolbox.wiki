This document describes the process of how the deep learning (DL) models trained with nnUNet are integrated into SCT. 

## 1. Preparing the model release

Please consult the NeuroPoly Intranet page "[**Deep Learning Models**](https://intranet.neuro.polymtl.ca/data/deeplearning-models.html#deep-learning-models)" for information on how to train and package your model release.

After following the above steps, you should grab the URL that points to a `.zip` download for your model:

![image](https://github.com/user-attachments/assets/a0863851-ab92-4223-9ef8-f530ea5fee95)

## 2. Creating a branch on Spinal Cord Toolbox

Once you have a URL for your model, you will want to make a branch on the SCT code repository. The branch should contain the following changes:

1. `spinalcordtoolbox/deepseg/models.py`
2. `doc-figures`
3. `documentation/source/user_section/command-line/sct_deepseg.rst`
4. `documentation/source/user_section/command-line/deepseg/{MODEL_NAME}.rst`
5. `testing/cli/test_sct_deepseg.py`

### 2.1 `models.py`

In order for this model to be used by SCT users, an entry in the same format as described in the [`models.py`](https://github.com/spinalcordtoolbox/spinalcordtoolbox/blob/master/spinalcordtoolbox/deepseg/models.py) file has to be made. This has to be done for both `MODELS` and `TASKS` dictionaries. 

For example, an entry in the `MODELS` dict looks like (note how in the `url` the zipped package in Step 1 is linked): 

```python
"model_seg_ms_lesion_mp2rage": {
    "url": [
        "https://github.com/ivadomed/model_seg_ms_mp2rage/releases/download/r20211223/model_seg_ms_lesion_mp2rage.zip"
    ],
    "description": "Segmentation of multiple sclerosis lesions on cropped MP2RAGE spinal cord data. To crop the "
                   "data you can first segment the spinal cord using the model 'model_seg_ms_sc_mp2rage' and "
                   "then crop the MP2RAGE image using 'sct_crop_image -i IMAGE -m IMAGE_seg'",
    "contrasts": ["mp2rage"],
    "default": False,
},
```

### 2.2 `doc-figures`

Next, you will need to make a figure for your model and add it to the [`doc-figures`](https://github.com/spinalcordtoolbox/doc-figures) repository.

- Go to the Google Slides presentation [sct_deepseg.rst model figures](https://docs.google.com/presentation/d/1y38emw3TB6TAtkcVDIokl2iPBLWfMClER2IvkZbg5DA/edit#slide=id.g305f7cf03a1_2_11), duplicate one of the figures, and replace the image and text.
- Export your slide as `.png`
- Upload it directly to the [`doc-figures`](https://github.com/spinalcordtoolbox/doc-figures) repo inside the [`sct_deepseg`](https://github.com/spinalcordtoolbox/doc-figures/tree/master/sct_deepseg) folder (no need for PR)

### 2.3 `sct_deepseg.rst`

Once your figure has been hosted in the repo, you should add a new entry into the "[**Model Gallery**](https://spinalcordtoolbox.com/stable/user_section/command-line/sct_deepseg.html#sct-deepseg)" page for `sct_deepseg`. This will help to advertise your model to SCT's users.

Editing this page consists of several small changes:

- Finding the section that best corresponds to your model type.
- Adding the link to your image to the list of images for that section. 
   ```rst
   .. |spinalcord| image:: https://raw.githubusercontent.com/spinalcordtoolbox/doc-figures/master/sct_deepseg/contrast_agnostic.png
      :target: deepseg/spinalcord.html
   ```
- Adding an entry to the "list-table" for that section. (**IMPORTANT**: Must be only 3 entries per row, so make sure each `*` bullet point has exactly 3 `-` entries.)
   ```rst
   .. list-table::
      :align: center
      :widths: 25 25 25
   
      * - |spinalcord| ``spinalcord``
   ```
- Adding an entry to the Table of Contents at the very bottom of the page (used for the left sidebar in the documentation).
   ```rst
   .. toctree::
      :hidden:
      :maxdepth: 2
   
      deepseg/spinalcord
   ```

### 2.4 `{MODEL_NAME}.rst`

Next, you will need to create a new page for your model. This is the page that will be opened when the user clicks on the model in the Model Gallery. 

> **Example**
> A model named `spinalcord` should have a page called `spinalcord.rst`. When the documentation gets built, the page will be converted to a page called [`spinalcord.html`](https://spinalcordtoolbox.com/latest/user_section/command-line/deepseg/spinalcord.html). This is the page that got referenced earlier when we wrote `:target: deepseg/spinalcord.html`

The page is very simple, just containing some code that will print the argparse help for your model:

```rst
spinalcord
==========
                
.. argparse::
   :ref: spinalcordtoolbox.scripts.sct_deepseg.spinalcord
   :prog: sct_deepseg spinalcord
   :markdownhelp:
```

### 2.5 `test_sct_deepseg.py`

Lastly, you will need to add a test for your model. Thankfully, we have already written the tests for you. You just need to add a few extra lines so that the test will run on your model.

- Go to `testing/cli/test_sct_deepseg.py`
- Find the test that best matches your model.
   - If your model outputs a single binary segmentation file, then you will update the test `test_segment_nifti_binary_seg`
   - If your model is multiclass (e.g. lesion+SC, GM+WM, etc.) then you will update the test `test_segment_nifti_multiclass`
- Add a new entry to the list of models immediately above the test
   - The tests use something called "`pytest.mark.parametrize`". What this does is define a set of parameters (e.g. `'fname_image, fname_seg_manual, fname_out, task, thr'`), then allow you to specify those parameters to run the test on that data.
   - For example, the parameter entry for the `spinalcord` model looks like this:
      ```python
          (sct_test_path('t2s', 't2s.nii.gz'),
           sct_test_path('t2s', 't2s_seg-deepseg.nii.gz'),
           't2s_seg_deepseg.nii.gz',
           'spinalcord',
           None),
      ```
   - What this means is: `t2s.nii.gz` is used for `fname_image`; `t2s_seg-deepseg.nii.gz` is for the ground truth; `t2s_seg_deepseg.nii.gz` is the output segmentation name; `spinalcord` is the model name; no thresholding (`-thr`) is applied to the raw output.

## 3. Opening a pull request for your branch

These changes have to first be approved by a SCT developer through a Pull Request (PR) in the SCT's repository before they can be merged into the `master` branch. 

Once the PR has been approved, the model will be available on the `master` branch. It may take some time until the next release is created.:

    * All the available models can be viewed using the following command `sct_deepseg -h`, with more details found in `sct_deepseg -list-tasks`. 
    * The (new) model can be downloaded and extracted using `sct_deepseg <task_name> -install`
    * Then, inference can be run using this model from this command `sct_deepseg <task_name> -i img.nii.gz`. Note, the task name is the same name that is in the `TASKS` dict in the `spinalcordtoolbox/deepseg/models.py` file.