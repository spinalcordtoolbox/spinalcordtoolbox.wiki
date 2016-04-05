# Testing

## isct_test_function

Below are example commands:

**sct_register_to_template**
~~~
isct_test_function -f sct_register_to_template -d data/sct_testing_small/ -p \"-i t2/t2.nii.gz -s t2/t2_seg_manual.nii.gz -l t2/labels.nii.gz\" -v 1
~~~

**sct_label_vertebrae**
~~~
isct_test_function -f sct_label_vertebrae -d /Volumes/data_shared/sct_testing/small/ -p \"-i t2/t2.nii.gz -s t2/t2_seg_manual.nii.gz -o t2_seg_labeled.nii.gz -r 0\"
~~~

## Data 

### Light data

Light testing data to use for Travis, users and developers.
~~~~
git clone https://github.com/neuropoly/sct_testing_data.git
~~~~
Environment variable: **SCT_TESTING_DATA_DIR**

### Large dataset

~~~~
data_shared/sct_testing/small/ --> small heterogeneous data for quick testing
data_shared/sct_testing/large/ --> everything you can find
~~~~

Data management:
~~~~
sct_testing/large/
              |---- t2/
                     |---- t2.nii.gz --> image
                     |---- t2_seg_manual.nii.gz --> gold-standard segmentation
                     |---- t2_labeled_center_manual.nii.gz --> labeled point in the middle of vert. body
                     |---- init_label_vertebrae.txt --> text file to initiate sct_label_vertebrae
              |---- t1/
                     |---- t1.nii.gz --> image
                     |---- t1_seg_manual.nii.gz --> gold-standard segmentation
                     |---- t1_labeled_center_manual.nii.gz --> labeled point in the middle of vert. body
                     |---- init_label_vertebrae.txt --> text file to initiate sct_label_vertebrae
              |---- mt/
                     |---- mt0.nii.gz --> image
                     |---- mt1.nii.gz --> image
                     |---- mt0_seg_manual.nii.gz --> gold-standard segmentation
~~~~

#### status for testing

used in sct_testing:
~~~
status=0 --> pass
status=200 --> file or folder does not exist in testing data
status=1,256,512,... --> crash
status=99 --> integrity fail
~~~

#### TODO

sct_register_to_template
  - data with labels 2-9, 2-10, 3-11, 2-5-9, 2-5-10, 2-20

sct_straighten_spinalcord
  - data with various FOV (e.g. Falk)
  - data with different curvature




### Testing computers at NeuroPoly

List of stations where SCT is installed:
  - **pass**: OSX Mountain Lion, user installation: sct/sct33
  - **monk**: OSX Mountain Lion, user installation: sct/sct33
  - **ferguson**: Debian, user installation: sct/sct333; dev installation: neuropoly/___
### Testing datasets
