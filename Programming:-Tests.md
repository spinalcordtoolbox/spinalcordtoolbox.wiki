# Introduction

SCT has two main types of tests: 

* **Unit tests:** Located in `unit_testing/`. Tests are run using `pytest`. Tests focus on individual modules/functions in isolation.
* **Functional tests:** Located in `testing/`. Tests are run using `sct_testing`. Tests focus on testing processing pipelines. This is done by running CLI scripts, which chain image processing steps together.

> **Note**: There is ongoing discussion to use `pytest` for SCT's functional tests instead of `sct_testing`. Please refer to Issue [#2893](https://github.com/neuropoly/spinalcordtoolbox/issues/2893) for more information.

# Writing SCT tests

### General recommendations

* Ensure your tests clean up after themselves, so that no new files are left behind. Ideally, the test data directory (`sct_testing_data/`) should be left in the same state it was in prior to the test.

### Unit tests

TODO: Write guide for `pytest` tests.

### Functional tests

The function that runs the test is called `sct_testing`. It calls a test script called `test_myfunction`. For example, the test for `sct_propseg` is called `test_sct_propseg.py`. All test functions are located under `$SCT_DIR/testing`.
A test function has at least:
- `init()` --> defines default arguments
- `test_integrity()` --> for integrity testing.
If integrity testing requires an external ground-truth file, this file needs to be specified as an input argument of the function, with the flag `-igt`. Example: `sct_propseg -i t2.nii.gz -c t2 -igt t2_seg_manual.nii.gz`.
Also see examples of testing functions with and without integrity testing:
- `test_sct_apply_transfo`: https://github.com/neuropoly/spinalcordtoolbox/blob/jca_issue1452/testing/test_sct_apply_transfo.py
- `test_sct_propseg`: https://github.com/neuropoly/spinalcordtoolbox/blob/jca_issue1452/testing/test_sct_propseg.py
  - `sct_propseg` (-igt flag): https://github.com/neuropoly/spinalcordtoolbox/blob/jca_issue1452/scripts/sct_propseg.py#L317
- `sct_test_detect_pmj`: https://github.com/neuropoly/spinalcordtoolbox/blob/jca_issue1452/testing/test_sct_detect_pmj.py

SCT's functional tests also rely on status codes.

~~~
status=0 --> pass
status=200 --> input file not found
status=201 --> ground truth file not found
status=1,256,512,... --> crash
status=99 --> integrity fail
~~~
