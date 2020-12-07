# Introduction

SCT has two main types of tests: 

1. **Unit tests** (`unit_testing/test_${module}.py`)
    - They test individual modules/functions in the `spinalcordtoolbox` Python API, or isolated functions in CLI scripts (but not the full script).
    - Tests are written and run using `pytest`. 
2. **Functional tests** (`unit_testing/cli/test_cli_${sct_function}.py`)
    - They test SCT's CLI scripts in full (as if called by a user). 
    - Tests are written and run using `pytest`, and use `sct_script.main()` to call the CLI script.
    - **Note:** Some tests in this folder are written with the `pytest_console_scripts` library. These provide backwards compatibility with the old/deprecated tests (`testing/` directory) that were written using the `sct_testing` method. New functional tests should **not** use this method.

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

These tests exist in the `unit_testing/cli/` folder. As new tests are written, they should gradually phase out the old functional tests (see the section below). So, double-check the `testing/` folder for redundancy between old and new tests, and remove older tests when possible. 

For the newer tests, please follow these guidelines:

* Should be written in `unit_testing/cli/sct_cli_${sct_function}.py`
* Should call the script using `sct_function.main(args)` instead of using `subprocess`/`sct.run`. This allows things like `pytest.raises` to be used if [checking for an expected exception.](https://docs.pytest.org/en/stable/assert.html#assertions-about-expected-exceptions)
* Shared initialization/setup logic should be implemented [in a fixture](https://docs.pytest.org/en/stable/fixture.html).
* Sets of `(input_data/expected_results)` can be passed to the functional test via [parameterization](https://docs.pytest.org/en/stable/parametrize.html).
* Should make a best effort at testing the main functionalities provided by the `sct_function`.
* Should not call logic from another `sct_function`. That would be a higher-level functional test (TBD where to put? perhaps `unit_testing/meta/${meta_test_name}.py`?)

### NO LONGER USED: Functional tests (sct_testing)

These older tests are stored in the `testing/` directory. The way they are called is by using `sct_testing` inside `unit_testing/cli/` tests with the suffix `_backwards_compatibility`. For example: 

```python
@pytest.mark.script_launch_mode('subprocess')
def test_sct_deepseg_sc_backwards_compat(script_runner):
    ret = script_runner.run('sct_testing', '--function', 'sct_deepseg_sc')
    logger.debug(f"{ret.stdout}")
    logger.debug(f"{ret.stderr}")
    assert ret.success
    assert ret.stderr == ''
```

These tests should be gradually phased out. The guidelines below are preserved for reference to explain design choices made for those tests.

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

