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

For a more comprehensive list of lab computers, please visit https://www.neuro.polymtl.ca/internal_resources/list_of_computers#list_of_computers_at_neuropoly

### Email alert

Add this to the command (example below with polymtl smtp):
~~~
-email email_to="XXX",email_from="XXX@polymtl.ca",login="XXX",passwd="XXX",smtp_host="smtp.polymtl.ca"
~~~



