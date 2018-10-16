### Checklist for creating a new release:
- Test the `batch_processing.sh` and make sure the numerical outputs as well as the fsleyes outputs are good.
- Make sure to create a **milestone** for the new release and to include it in all relevant PRs.
- Make sure that PRs [labels](https://github.com/neuropoly/spinalcordtoolbox/blob/master/CONTRIBUTING.rst#other-pr-fields) are correct.
- from branch `master`, create new temporary branch (example: `jca/v3.2.5`)
- update CHANGES.md by running the following commands and then copy/pasting the content of the output file `changelogXXX.md`
~~~
$SCT_DIR/python/bin/python $SCT_DIR/install/sct_changelog.py
~~~
- commit+push to `jca-release`
- checkout branch `release`
- merge `jca-release` into `release`
- edit version.txt (example: 3.0.1), commit, then push
- Test the release
  - download the release from the release branch
  - install it
  - run `batch_processing.sh`
  - OPTIONAL: test course material:
    - sct_download_data -d course_hawaii17
    - cd sct_course-hawaii17/multi_subject
    - `./run_all.sh`
- on [GitHub/releases](https://github.com/neuropoly/spinalcordtoolbox/releases): create new release (new tag will be created automatically)
  - **IMPORTANT**: add "v" before tag version. Example: v3.0 
  - **IMPORTANT**: choose Target: release
  - Description: Copy/paste the following:

~~~
[Release notes and Changelog](https://github.com/neuropoly/spinalcordtoolbox/blob/release/CHANGES.md)

Results of `batch_processing.sh`:
COPY/PASTE RESULTS HERE
~~~
- Update `master`:
  - checkout `jca-release`
  - create a PR to merge `jca-release` into `master`

### Versioning pipeline:
Version is indicated in file **version.txt**:

    X.Y_dev       development
    X.Y_betaZ     beta
    X.Y           stable version
    X.Y.Z.        patch for version X.Y

![github_branches](https://cloud.githubusercontent.com/assets/2482071/10404982/17eae938-6ea4-11e5-85f9-f2d942b2a73f.png)

Useful links:
http://semver.org/