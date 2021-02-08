This page is about running SCT's test suite. If you would like to write new tests for SCT, please refer to the **[Tests](Programming%3A-Tests)** Wiki page.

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

Entries within [`setup.cfg`](https://github.com/neuropoly/spinalcordtoolbox/blob/master/setup.cfg) file define which `pytest` settings are included by default. At time of writing, these are:

```ini
[tool:pytest]
addopts = --verbose --numprocesses auto --dist=loadscope
python_files = unit_testing/test_*.py unit_testing/cli/test_*.py
```

### Accessing stdout during testing

We use the `pytest-xdist` plugin to enable parallelization for our test suite. However, by design [`pytest-xdist` uses `stdin`/`stdout` to control execution](https://github.com/pytest-dev/pytest/issues/1693#issuecomment-233282644). This means we [cannot view the output of `stdout`](https://stackoverflow.com/a/46111048), which prevents us from using the [`-s`](https://stackoverflow.com/a/14414325) and [`-r`](https://stackoverflow.com/a/59156707) pytest options.

If you want to get around this locally, there are a few things you can do: 

1. If you need to quickly print something, use `logging.warning`, which prints to `stderr` instead.
2. For a more permanent solution, you can disable `pytest-xdist` locally by creating a [`pytest.ini`](https://docs.pytest.org/en/stable/customize.html#pytest-ini) file in SCT's root directory, containing the following:

```ini
# pytest.ini
#
# This file overrides '/setup.cfg' locally. It includes an edit that disable the pytest-xdist plugin. 
# This is to work around pytest-xdist's stdout issue: 
#     https://github.com/pytest-dev/pytest/issues/1693#issuecomment-233282644

[pytest]
# Tweak to setup.cfg's 'addopts': Add "-p no:xdist" and remove "--numprocesses auto --dist=loadscope" 
addopts = --verbose -p no:xdist
python_files = unit_testing/test_*.py unit_testing/cli/test_*.py
``` 

You may want to also add this new `pytest.ini` file to your local project-scoped gitignore file ([`/.git/info/exclude`](https://git-scm.com/docs/gitignore#_description)) so that you don't accidentally commit it.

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