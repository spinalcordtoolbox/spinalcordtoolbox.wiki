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

