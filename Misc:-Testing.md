# Introduction

SCT has two main types of tests: 

* **Unit tests:** Located in `unit_testing/`, run using `pytest`, focused on testing individual modules/functions in isolation.
* **Functional tests:** Located in `testing/`, run using `sct_testing`, focused on testing processing pipelines (by using CLI scripts).

> **Note**: There is ongoing discussion to replace `sct_testing` with `pytest` for SCT's functional tests. Please refer to Issue [#2893](https://github.com/neuropoly/spinalcordtoolbox/issues/2893) for more information.

# Writing SCT tests

### Unit tests

TODO: Write guide for `pytest` tests.

### Functional tests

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

SCT's functional tests also rely on status codes.

~~~
status=0 --> pass
status=200 --> input file not found
status=201 --> ground truth file not found
status=1,256,512,... --> crash
status=99 --> integrity fail
~~~

# Running SCT tests

### Unit tests

To run unit testing in local SCT installation:
```bash
cd XXX  # move to a temp directory where a bunch of crap will be created locally
source ${SCT_DIR}/python/etc/profile.d/conda.sh
conda activate venv_sct
pytest $SCT_DIR
```

### Functional tests

TODO: Write guide for running functional tests.

### Changing your shell

To change the default shell for testing purpose, use the following command (example below to change for tcsh):
~~~
chsh -s /bin/tcsh
~~~

 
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

### Email alert

Add this to the command (example below with polymtl smtp):
~~~
-email email_to="XXX",email_from="XXX@polymtl.ca",login="XXX",passwd="XXX",smtp_host="smtp.polymtl.ca"
~~~

# Testing data 

### sct_testing_data
Light testing data to use for Travis, users and developers.
To download:
~~~~
sct_download_data -d sct_testing_data
~~~~

### duke:sct_testing/large
Large database of data from different sites, vendors, pathologies, quality. BIDS-compatible. Data related to an SCT issue are named: `sub-issueXXXX` (with XXXX being the issue number). Data from SCT users (isolated cases) are named: `sub-userXXXX` (with XXXX being incremented). Do not forget to add the entry to the .tsv file, with the information from the site.

To get the data, connect with your polygrames account (using AFP) to connect to the large dataset for exhaustive testing. 

### File naming convention:
see sct_testing/large/README.txt

### Generate ground-truth data

Use this script to go faster: `132.207.65.40/Public_JCA/sct_testing/sct_testing/batch_generate_ground_truth_data.sh`

