We use `pytest` to verify that `spinalcordtoolbox` is working correctly. SCT has two main types of tests: [**Unit Tests**](#unit-tests), which test individual functions in SCT's Python API, and [**Functional Tests**](#functional-tests), which test SCT's CLI scripts.

For instructions on how to run the test suite, refer to the **[Running the test suite](https://github.com/neuropoly/spinalcordtoolbox/wiki/Testing%3A-Running-the-test-suite)** Wiki page.


## General recommendations

Below are some general recommendations that apply to all kinds of tests:

* For input data, you can use real anatomical data from `sct_testing_data/`, or create dummy data using a Pytest fixture. Further details can be found on the **[Test data](https://github.com/spinalcordtoolbox/spinalcordtoolbox/wiki/Testing%3A-Datasets)** Wiki page.
* [**Parametrization**](https://github.com/neuropoly/spinalcordtoolbox/wiki/Programming:-Test-data#parametrization) can be used to repeat tests across multiple different test cases.
* Use the built-in pytest fixture [`tmp_path`](https://docs.pytest.org/en/stable/reference.html#std-fixture-tmp_path) as an output folder. This ensures that no new files are left behind by your tests. Ideally, the test data directory (`sct_testing_data/`) should be left in the same state it was in prior to the test. 
* Use logging in tests (don't print).
* It is a good idea to test the `pass` case and the `fail` case as well.
* Try not to repeat yourself. If you're using the same setup/initialization steps across multiple tests, consider grouping them into a [fixture](https://docs.pytest.org/en/stable/fixture.html).


## Unit tests

Unit tests exist in the `unit_testing/` directory, and are grouped by module into test files called `test_${module}.py`. They test individual modules/functions in the `spinalcordtoolbox` Python API, or isolated functions in CLI scripts (but not the full script).

For tests, please follow these guidelines:

- Unit tests should aim to be simple and specific.
- Unit tests should aim to avoid coupling/interdependence.
- Unit tests should not cause unexpected side effects (modify an input file, create unwanted artefacts on the filesystem, etc).


## Functional tests

Functional tests exist in the `unit_testing/cli/` folder.

> **Yes**, this is confusing... functional tests in the "unit testing" folder. There is an open issue to reorganize the tests [here](https://github.com/spinalcordtoolbox/spinalcordtoolbox/issues/3219), and I want to handle this ASAP. -JN.)

The functional tests are grouped by script into test files called `sct_cli_${sct_function}.py`. As new tests are written, they should gradually phase out the [**Old functional tests**](https://github.com/neuropoly/spinalcordtoolbox/wiki/Testing:-sct_testing). So, double-check the `testing/` folder for redundancy between old and new tests, and remove older tests when possible. 

For the newer tests, please follow these guidelines:

* Call the CLI script using `sct_function.main(args)` instead of using `subprocess`/`sct.run`. This allows things like `pytest.raises` to be used if [checking for an expected exception.](https://docs.pytest.org/en/stable/assert.html#assertions-about-expected-exceptions)
* Should make a best effort at testing the main functionalities provided by the `sct_function`.
* Should not call logic from another `sct_function`. That would be a higher-level functional test (TBD where to put? perhaps `unit_testing/meta/${meta_test_name}.py`?)