# Testing your contribution using existing SCT tests

This page is about running SCT's test suite. If you would like to write new tests for SCT, please refer to the **[Tests](Programming%3A-Tests)** Wiki page.

### Unit/functional tests

Unit tests and functional tests are run using `pytest`. They are run as part of SCT's continuous integration builds. If you would like to test locally, however, you can simply activate the sct `venv` and run `pytest`:

``` bash
# Setup environment
cd $SCT_DIR
source python/etc/profile.d/conda.sh
conda activate venv_sct

# Run all of the tests
pytest . 

# Run only one test module
pytest unit_testing/cli/test_cli_sct_deepseg.py
```

### batch_processing.sh

In addition to the test suites above, SCT also provides a shell script called `batch_processing.sh` to demonstrate typical usage of many scripts. While not a proper test, it can sometimes catch errors that existing tests miss, so consider running this script when submitting a larger contribution. You can execute this script as follows:


```bash
cd $SCT_DIR
./batch_processing.sh
```

### Changing your shell

To change the default shell for testing purpose, use the following command (example below to change for tcsh):

```bash
chsh -s /bin/tcsh
```