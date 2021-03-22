This page is about running SCT's test suite. If you would like to write new tests for SCT, please refer to the **[Writing New Tests](https://github.com/neuropoly/spinalcordtoolbox/wiki/Testing%3A-Writing-new-tests)** Wiki page.

## Pytest

### Running unit/functional tests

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

### Global pytest configuration

Entries within [`setup.cfg`](https://github.com/neuropoly/spinalcordtoolbox/blob/master/setup.cfg) file define which `pytest` settings are applied by default. At time of writing, these are:

```ini
[tool:pytest]
addopts = --verbose
python_files = unit_testing/test_*.py unit_testing/cli/test_*.py
```

You can override these settings locally by adding a separate [`pytest.ini`](https://docs.pytest.org/en/stable/customize.html#pytest-ini) file. This takes precedence over `setup.cfg`.

### A note about parallelization

SCT does not currently use parallelization for tests. `pytest-xdist` was used for several months, however its downsides outweighed its benefits, so it was removed. (See [PR #3212](https://github.com/neuropoly/spinalcordtoolbox/pull/3212) for more context.)

## `batch_processing.sh`

In addition to the test suites above, SCT also provides a shell script called `batch_processing.sh` to demonstrate typical usage of many scripts. While not a proper test, it can sometimes catch errors that existing tests miss, so consider running this script when submitting a larger contribution. You can execute this script as follows:


```bash
cd $SCT_DIR
./batch_processing.sh
```

## Changing your shell

To change the default shell for testing purpose, use the following command (example below to change for tcsh):

```bash
chsh -s /bin/tcsh
```