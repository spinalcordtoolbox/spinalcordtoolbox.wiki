# Unit tests

To run unit testing in local SCT installation:
```bash
cd XXX  # move to a temp directory where a bunch of crap will be created locally
source ${SCT_DIR}/python/etc/profile.d/conda.sh
conda activate venv_sct
pip install pytest pytest-cov
pytest $SCT_DIR
```
# Docker

To test SCT on a specific OS, Docker container can be used. First, [install Docker](https://docs.docker.com/install/). Then, follow instructions below for creating OS-specific SCT installation and testing. 

For Ubuntu:
```bash
# in the Terminal
docker pull ubuntu:16.04
docker run -it ubuntu
# in docker container
apt-get update
yes | apt install git curl bzip2 which gcc # gcc is used for compiling nipy-- hopefully this is temporary
```

For Centos7:
```bash
# in Terminal
docker pull centos:latest
docker run -it centos:latest
# in docker container
yum -y install git bzip2 gcc wget which mesa-libGL
```

After having installed your favorite OS, run SCT installer:
```bash
git clone https://github.com/neuropoly/spinalcordtoolbox.git sct
cd sct
yes | ./install_sct
export PATH="/sct/bin:${PATH}"
sct_check_dependencies
sct_testing
```

[Here](https://www.neuro.polymtl.ca/tips_and_tricks/docker#modify_a_docker_image) is a list of useful Docker commands.

# Make your SCT function testing-compatible
The function that runs the test is called `sct_testing`. It calls a test script called `test_myfunction`. For example, the test for `sct_propseg` is called `test_sct_propseg.py`. All test functions are located under `$SCT_DIR/testing`.
A test function has at least:
- `init()` --> defines default arguments
- `test_integrity()` --> for integrity testing.
If integrity testing requires an external ground-truth file, this file needs to be specified as an input argument of the function, with the flag `-igt`. Example: `sct_propseg -i t2.nii.gz -c t2 -igt t2_seg_manual.nii.gz`.
Also see examples of testing functions with and without integrity testing:
- `test_sct_apply_transfo`: https://github.com/neuropoly/spinalcordtoolbox/blob/jca_issue1452/testing/test_sct_apply_transfo.py
- `test_sct_propseg`: https://github.com/neuropoly/spinalcordtoolbox/blob/jca_issue1452/testing/test_sct_propseg.py
  - `sct_propseg` (-igt flag): https://github.com/neuropoly/spinalcordtoolbox/blob/jca_issue1452/scripts/sct_propseg.py#L317
- `sct_test_detect_pmj`: https://github.com/neuropoly/spinalcordtoolbox/blob/jca_issue1452/testing/test_sct_detect_pmj.py
 
# Computers

  - **pass**: OSX Mountain Lion, user installation: sct/sct33
  - **monk**: OSX Mountain Lion, user installation: sct/sct33
  - **ferguson**: Debian, user installation: sct/sct333; dev installation: neuropoly/___
  - **bireli**: Ubuntu, dev installation: neuropoly/___
  - **joplin**: 64-core
  - **rosenberg**: 40-core, CentOS, dev installation: neuropoly/___
  - **stark**: Supercomputer at UNF (64 cores). Note: sct_testing/large is installed on STARK computer under julien/data/sct_testing/large. To update it using rsync, use the script: ```@django/Users/jcohen/maintenance/update_testing_large_on_stark.sh```
  - **cedar**: Supercomputer from Compute Canada. 
    - for details on how to launch a job, see (internal): https://www.neuro.polymtl.ca/internal_resources/list_of_computers/clusters#cedar_cc
    - sct_testing/large is installed under `/home/jcohen/data`. In order to sync it with NeuroPoly's sct_testing, use the following maintenance script:
```@django/Users/jcohen/maintenance/cedar_sync_testing_large.sh ```

# Syntax

Below are example commands:

**sct_get_centerline**
~~~
sct_pipeline -f sct_get_centerline -d ${PATH_TESTING} -p \"-i t2/t2.nii.gz -c t2\"
~~~

**sct_propseg**
~~~
sct_pipeline -f sct_propseg -d ${PATH_NEUROPOLY}/sct_testing/large/ -p \"-i t1/t1.nii.gz -c t1\"
~~~

**sct_propseg** (with two contrasts tested)
~~~
sct_pipeline -f sct_propseg -d ${PATH_NEUROPOLY}/sct_testing/large/ -p \"-i t1/t1.nii.gz -c t1\" -p \"-i t2/t2.nii.gz -c t2\"
~~~

**sct_register_to_template**
~~~
sct_pipeline -f sct_register_to_template -d ${PATH_NEUROPOLY}/sct_testing/large/ -p \"-i t2/t2.nii.gz -s t2/t2_seg_manual.nii.gz -l t2/labels.nii.gz -igt ${SCT_DIR}/data/PAM50/template/PAM50_cord.nii.gz\" -test-integrity 1
~~~

**sct_label_vertebrae**
~~~
sct_pipeline -f sct_label_vertebrae -d /Volumes/data_raid/data_shared/sct_testing/large/ -p \"-i t1/t1.nii.gz -s t1/t1_seg_manual.nii.gz -c t1 -v 2\"
~~~

**sct_segment_graymatter**
~~~
sct_pipeline -f sct_segment_graymatter -d ${PATH_NEUROPOLY}/sct_testing/large/ -p \"-i t2s/t2s.nii.gz -s t2s/t2s_seg_manual.nii.gz -vertfile None -ref t2s/t2s_gmseg_manual.nii.gz\"
~~~

**sct_maths** (Useful for debugging sct_pipeline)
~~~
sct_pipeline -f sct_maths -d /Users/julien/data/sct_test_function_small -p \"-i t2/t2.nii.gz -percent 95 -o t2_95.nii.gz\"
~~~

**sct_label_utils**
~~~
sct_pipeline -f sct_label_utils -d ${PATH_NEUROPOLY}/sct_testing/large/
~~~


## Email alert

Add this to the command (example below with polymtl smtp):
~~~
-email email_to="XXX",email_from="XXX@polymtl.ca",login="XXX",passwd="XXX",smtp_host="smtp.polymtl.ca"
~~~

# Data 

## sct_testing_data
Light testing data to use for Travis, users and developers.
Location:
~~~~
https://github.com/neuropoly/spinalcordtoolbox/releases/download/v3.0_beta17/sct_testing_data.zip
~~~~

## duke:/mri/sct_testing/large
Connect with your polygrames account (using AFP) to connect to the large dataset for exhaustive testing. To manage the testing file metadata, visit [tristano web site](http://tristano.neuro.polymtl.ca). Instructions on how to add manually segmented files and generate a custom json dataset for testing is available on the site. Please contact either Julien or George to provide you with an account if you don't have one.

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
"label_disks": "Benjamin De Leener
}
~~~

## Generate ground-truth data

Use this script to go faster: `132.207.65.40/Public_JCA/sct_testing/sct_testing/batch_generate_ground_truth_data.sh`

### status for testing

used in sct_testing:
~~~
status=0 --> pass
status=200 --> input file not found
status=201 --> ground truth file not found
status=1,256,512,... --> crash
status=99 --> integrity fail
~~~
