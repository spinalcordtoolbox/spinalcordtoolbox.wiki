# Computers

  - **pass**: OSX Mountain Lion, user installation: sct/sct33
  - **monk**: OSX Mountain Lion, user installation: sct/sct33
  - **ferguson**: Debian, user installation: sct/sct333; dev installation: neuropoly/___
  - **bireli**: Ubuntu, dev installation: neuropoly/___

# Docker

Example for Ubuntu 14.04
~~~
docker run -it ubuntu:trusty /bin/bash
~~~
Inside docker:
~~~
sudo apt-get update
apt-get install git-all
sudo apt-get install curl
cd home
git clone --depth=1 -b <branch> https://github.com/neuropoly/spinalcordtoolbox.git
cd spinalcordtoolbox
./install_sct
~~~

# Syntax

Below are example commands:

**sct_propseg**
~~~
isct_test_function -f sct_propseg -d /Volumes/data_raid/data_shared/sct_testing/large/ -p \"-i t1/t1.nii.gz -c t1\"
~~~

**sct_register_to_template**
~~~
isct_test_function -f sct_register_to_template -d /Volumes/data_raid/data_shared/sct_testing/large/ -p \"-i t2/t2.nii.gz -s t2/t2_seg_manual.nii.gz -l t2/labels.nii.gz\" -v 1
~~~

**sct_label_vertebrae**
~~~
isct_test_function -f sct_label_vertebrae -d /Volumes/data_raid/data_shared/sct_testing/large/ -p \"-i t1/t1.nii.gz -s t1/t1_seg_manual.nii.gz -c t1 -v 2\"
~~~

# Data 

## data_shared
- In charge of the database: Ben
- Students can create a new sheet if needed (e.g., subject list for template, for article, etc.)

## sct_testing_data
Light testing data to use for Travis, users and developers.
Location:
~~~~
https://github.com/neuropoly/spinalcordtoolbox/releases/download/v3.0_beta17/sct_testing_data.zip
~~~~

## data_shared/sct_testing/large
Large dataset for exhaustive testing.

## data_shared/sct_testing/brain
Brain data that includes small portion of the cervical cord. Example: HCP data.

## File naming convention:
~~~~
sct_testing/large/
     |--- center_subject_id/
              |---- dataset_description.json --> description of dataset. See below for example
              |---- contrast/ (Note: if several orientations and sequence, use e.g: contrast_sag/ax_stir. For a list of sequences, see: https://docs.google.com/spreadsheets/d/1XpvfM5vn5K6pzlvHYh9TcERSigz2fmsm_uzN7WoSdKA
                     |---- filename.nii.gz --> (note: the "filename" usually the same as contrast, e.g., t2. However, in case of mtr folder that includes mt0 and mt1, it might be different)
                     |---- filename_seg_manual.nii.gz --> manual cord segmentation
                     |---- filename_gmseg_manual.nii.gz --> manual GM segmentation
                     |---- filename_lesion_manual.nii.gz --> manual lesion segmentation
                     |---- filename_labeled_center_manual.nii.gz --> labeled point in the middle of vert. body
                     |---- labels.nii.gz --> labeled points (2) for testing sct_register_to_template
                     |---- init_label_vertebrae.txt --> text file to initiate sct_label_vertebrae
                     |---- segmentation_description.json --> description of segmentations (authors). See below for example
~~~~

subject directory: **dataset_description.json**
~~~
{
"Center":"unf",
"Study":"errsm",
"Subject":"03",
"Pathology":"HC", --> See: https://docs.google.com/spreadsheets/d/1XpvfM5vn5K6pzlvHYh9TcERSigz2fmsm_uzN7WoSdKA/edit#gid=2144487719
"PAM50":"x", --> 0 or 1 depending if it was used for PAM50. See: https://docs.google.com/spreadsheets/d/1XpvfM5vn5K6pzlvHYh9TcERSigz2fmsm_uzN7WoSdKA/edit#gid=1715881374
"gm_model":"x" --> 0 or 1 depending if it was used for gm_model. See: https://docs.google.com/spreadsheets/d/1XpvfM5vn5K6pzlvHYh9TcERSigz2fmsm_uzN7WoSdKA/edit#gid=157797095
}
~~~

contrast directory: **segmentation_description.json**
~~~
{
"cord": "Julien Cohen-Adad",
"gm": "Charley Gros",
"lesion": "Josefina"
}
~~~

## Generate ground-truth data

Use this script to go faster: `data_shared/sct_testing/batch_generate_ground_truth_data.sh`

### status for testing

used in sct_testing:
~~~
status=0 --> pass
status=200 --> input or ground-truth file not found
status=1,256,512,... --> crash
status=99 --> integrity fail
~~~

#### TODO

sct_register_to_template
  - data with labels 2-9, 2-10, 3-11, 2-5-9, 2-5-10, 2-20

### Testing datasets
