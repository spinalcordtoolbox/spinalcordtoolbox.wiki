> **Note:** The organization and usage of test data is currently an active point of discussion in [**Issue #3136**](https://github.com/neuropoly/spinalcordtoolbox/issues/3136).

This page is about choosing input data when writing test functions. Guidelines for writing the test functions themselves can be found on the [**Tests**](programming%3A-tests) Wiki page.

## Dummy data

Currently, dummy test data can be found in several places:

* Functions inside `spinalcordtoolbox/testing/create_test_data.py`
    * Check this first to see if you can import and re-use any of the dummy functions for your tests.
    * Used by `unit_testing/test_math.py`, `unit_testing/test_centerline.py`, and `unit_testing/test_deepseg_sc.py`.
* Fixtures inside test modules
    * Used on a per-module basis, e.g. in `unit_testing/test_image.py`, `unit_testing/test_reports.py`.

Here is an example of a dummy data fixture:

```python
@pytest.fixture
def fake_3dimage_custom(data):
    """
    :return: a Nifti1Image (3D) in RAS+ space
    """
    affine = np.eye(4)
    return nibabel.nifti1.Nifti1Image(data, affine)
```


## Real anatomical data: `sct_testing_data/`

This folder is downloaded at the start of each test session using a session-scoped Pytest fixture inside `conftest.py`. It contains MRI images for several different modalities/contrasts (`t1`, `t2`, `dmri`, etc.). It also contains processed versions of these images (segmented spinal cords, labeled spinal cords, etc.) so that you don't have to run time-consuming SCT CLI commands to setup your test data.

Real anatomical data is useful for creating realistic usage conditions. In many cases, however, these images are overkill for testing specific functions. As well, the testing data is maintained in [a separate repository](https://github.com/sct-data/sct_testing_data/), so changes there require us to remember to update the corresponding tests, which carries a risk of regressions. For these reasons, when possible, you should use [**dummy data**](#dummy-data) for your specific test functions.

## Parametrization

**Note:** This section is pending based on [Pull Request #3152](https://github.com/neuropoly/spinalcordtoolbox/pull/3152). Don't actually look at this yet! Focus on the sections above. :sweat_smile: 

Parametrization involves defining multiple sets of arguments for a single test, and is a compact way of producing multiple test cases for a single test function. Typically, the `@pytest.mark.parametrize` decorator would be used to parametrize test functions. However, it has a big limitation: parametrization can't be used with fixtures. (https://github.com/pytest-dev/pytest/issues/349) 

To fix this, we use `@parametrize` from the [`pytest_cases`](https://smarie.github.io/python-pytest-cases/#why-pytest-cases) plugin instead. Example usage can be seen below:

```python
# Define a fixture function to generate artificial data
@pytest.fixture
def fake_3dimage_sct(fake_3dimage):
    """
    :return: an Image (3D) in RAS+ (aka SCT LPI) space
    shape = (7,8,9)
    """
    i = fake_3dimage
    img = Image(i.get_data(), hdr=i.header,
                orientation="LPI",
                dim=i.header.get_data_shape(),
                )
    return img

# Use "fixture_ref" to use the fixture as input for the test_image argument
@pytest_cases.parametrize("test_image", [fixture_ref(fake_3dimage_sct)])
def test_check_missing_label(test_image):
    # Test function goes here
```

Pytest devs [have commented](https://github.com/pytest-dev/pytest/issues/349#issuecomment-664373270) that they want to include `pytest_cases` into core functionality. If/when this happens, we should update our parametrization decorators accordingly.
