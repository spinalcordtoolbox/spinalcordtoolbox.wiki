# Introduction

SCT has two main types of tests: 

* **Unit tests:** Located in `unit_testing/test_${module}.py`. Tests are run using `pytest`. Tests focus on individual modules/functions in isolation.
* **Functional tests:** Located in `unit_testing/cli/test_cli_${sct_function}.py`. This directory contains:
   - Functional tests written with the `pytest_console_scripts` library. These provide backwards compatibility with the old/deprecated tests written using the `sct_testing` method. New functional tests should **not** use this method.
   - "Native" functional tests written using `pytest`. This is the preferred way to write functional tests.

Tests are run in parallel using the `pytest` command. The default configuration uses the `xdist` plugin to perform distributed testing (`num_workers == num_vcpu`). Tests are grouped by module for test functions and by class for test methods.

# Writing SCT tests

## General recommendations

* Ensure your tests clean up after themselves, so that no new files are left behind. Ideally, the test data directory (`sct_testing_data/`) should be left in the same state it was in prior to the test. 
    * The built-in pytest fixture [`tmp_path`](https://docs.pytest.org/en/stable/reference.html#std-fixture-tmp_path) provides an place to output files that will take care of cleanup automatically.
* Use logging in tests (don't print).
* It is a good idea to test the `pass` case and the `fail` case as well.

### Unit tests

- Unit tests should aim to be simple and specific.
- Unit tests should aim to avoid coupling/interdependence.
- Unit tests should not cause unexpected side effects (modify an input file, create unwanted artefacts on the filesystem, etc).
- It is preferable to generate input data instead of relying on external input data where possible. This avoids regressions caused by the external data changing without the test being updated.
- It is a good idea to [parameterize tests](https://docs.pytest.org/en/stable/parametrize.html).

### Functional tests (pytest)

* Should be written in `unit_testing/cli/sct_cli_${sct_function}.py`
* Shared initialization/setup logic should be implemented [in a fixture](https://docs.pytest.org/en/stable/fixture.html).
* Sets of `(input_data/expected_results)` can be passed to the functional test via [parameterization](https://docs.pytest.org/en/stable/parametrize.html).
* Should make a best effort at testing the main functionalities provided by the `sct_function`.
* Should not call logic from another `sct_function`. That would be a higher-level functional test (TBD where to put? perhaps `unit_testing/meta/${meta_test_name}.py`?)

### Functional tests (sct_testing)

See below for the previous guidelines written for `sct_testing` functional tests. They are preserved for reference to explain design choices made for tests in the `testing/` directory.

> The function that runs the test is called `sct_testing`. It calls a test script called `test_myfunction`. For example, the test for > `sct_propseg` is called `test_sct_propseg.py`. All test functions are located under `$SCT_DIR/testing`.
> A test function has at least:
> - `init()` --> defines default arguments
> - `test_integrity()` --> for integrity testing.
> If integrity testing requires an external ground-truth file, this file needs to be specified as an input argument of the function, with the flag `-igt`. Example: `sct_propseg -i t2.nii.gz -c t2 -igt t2_seg_manual.nii.gz`.
> Also see examples of testing functions with and without integrity testing:
> - `test_sct_apply_transfo`: https://github.com/neuropoly/spinalcordtoolbox/blob/jca_issue1452/testing/test_sct_apply_transfo.py
> - `test_sct_propseg`: https://github.com/neuropoly/spinalcordtoolbox/blob/jca_issue1452/testing/test_sct_propseg.py
>   - `sct_propseg` (-igt flag): https://github.com/neuropoly/spinalcordtoolbox/blob/jca_issue1452/scripts/sct_propseg.py#L317
> - `sct_test_detect_pmj`: https://github.com/neuropoly/spinalcordtoolbox/blob/jca_issue1452/testing/test_sct_detect_pmj.py
> 
> SCT's functional tests also rely on status codes.
> 
> ~~~
> status=0 --> pass
> status=200 --> input file not found
> status=201 --> ground truth file not found
> status=1,256,512,... --> crash
> status=99 --> integrity fail
> ~~~

