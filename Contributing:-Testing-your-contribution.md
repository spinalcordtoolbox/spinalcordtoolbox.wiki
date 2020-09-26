# Introduction

SCT has two main types of tests: 

* **Unit tests:** Located in `unit_testing/`. Tests are run using `pytest`. Tests focus on individual modules/functions in isolation.
* **Functional tests:** Located in `testing/`. Tests are run using `sct_testing`. Tests focus on testing processing pipelines. This is done by running CLI scripts, which chain image processing steps together.

> **Note**: There is ongoing discussion to use `pytest` for SCT's functional tests instead of `sct_testing`. Please refer to Issue [#2893](https://github.com/neuropoly/spinalcordtoolbox/issues/2893) for more information.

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

### batch_processing.sh

SCT also provides a shell script called `batch_processing.sh` to demonstrate typical usage of many scripts. `batch_processing.sh` is used in SCT's interactive workshop demos, as well. 

While not a proper test, it can sometimes catch errors that existing tests miss, so it can be worthwhile to run this script when submitting a larger contribution.

### Changing your shell

To change the default shell for testing purpose, use the following command (example below to change for tcsh):
~~~
chsh -s /bin/tcsh
~~~