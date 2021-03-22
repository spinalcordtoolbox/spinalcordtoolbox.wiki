# Dataset organization/structure

Please respect the following path/file naming:

```
- subject_x/
    - t1/
        - t1.nii.gz
    - t2/
        - t2.nii.gz
    - dmri/
        - dmri.nii.gz
        - bvecs.txt
        - bvals.txt
    - mt/
        - mt0.nii.gz
        - mt1.nii.gz
        - mtr.nii.gz
```

An example batch to process multi-parametric data can be found [here](https://github.com/neuropoly/spinalcordtoolbox/blob/master/batch_processing.sh)

# Datasets for testing

### sct_testing_data
Light testing data to use for Travis, users and developers.
To download:
~~~~
sct_download_data -d sct_testing_data
~~~~

### sct_example_data

Heavier than `sct_testing_data`. Used by `batch_processing.sh`.

### duke:sct_testing/large
Large database of data from different sites, vendors, pathologies, quality. BIDS-compatible. Data related to an SCT issue are named: `sub-issueXXXX` (with XXXX being the issue number). Data from SCT users (isolated cases) are named: `sub-userXXXX` (with XXXX being incremented). Do not forget to add the entry to the .tsv file, with the information from the site.

To get the data, connect with your polygrames account (using AFP) to connect to the large dataset for exhaustive testing. 

### File naming convention:
see sct_testing/large/README.txt

### Generate ground-truth data

Use this script to go faster: `132.207.65.40/Public_JCA/sct_testing/sct_testing/batch_generate_ground_truth_data.sh`