SCT versioning uses the following convention: MAJOR.MINOR.PATCH, where:
- MAJOR version when there are major incompatible API changes,
- MINOR version when there are minor API changes or new functionality in a backwards-compatible manner, and
- PATCH version when there are backwards-compatible bug fixes or enhancements.

Beta releases follow the following convention:
- MAJOR.MINOR.PATCH-beta.x (with x = 0, 1, 2, etc.)

SCT stable version is indicated in the file **version.txt**. For development version (on master), the version is "dev".

### Checklist for creating a new release
- Test the `batch_processing.sh` and make sure the numerical outputs as well as the fsleyes outputs are good.
- Make sure to create a **milestone** for the new release and to include it in all relevant PRs.
- Make sure that PRs [labels](https://github.com/neuropoly/spinalcordtoolbox/blob/master/CONTRIBUTING.rst#other-pr-fields) are correct.
- From branch `master`, create new temporary branch (example: `jca/vX.Y.Z`)
- Update CHANGES.md by running the following commands and then copy/pasting the content of the output file `changelogXXX.md`
~~~
$SCT_DIR/python/bin/python $SCT_DIR/install/sct_changelog.py
~~~
- Commit+push to `jca/vX.Y.Z` (Commit message: CHANGES.md: Updated for vXXX)
- ```git checkout release```
- ```git merge jca/vX.Y.Z```
- Edit version.txt (example: 3.0.1), commit, then push (Commit message: version.txt: Updated for vXXX)
- Test the release
  - download the release from the release branch
  - install it
  - run `batch_processing.sh`
  - OPTIONAL: test course material:
~~~
sct_download_data -d course_paris
cd sct_course-paris18/multi_subject
chmod 775 *
./run_process.sh 1_manual_labeling.sh
./run_process.sh 2_process_data.sh
./run_process.sh 3_compute_metrics.sh
~~~
- On [GitHub/releases](https://github.com/neuropoly/spinalcordtoolbox/releases): create new release (new tag will be created automatically)
  - **IMPORTANT**: add "v" before tag version. Example: v3.0 
  - **IMPORTANT**: choose Target: release
  - Description: Copy/paste the following:

~~~
[Release notes and Changelog](https://github.com/neuropoly/spinalcordtoolbox/blob/release/CHANGES.md)

Results of `batch_processing.sh`:
COPY/PASTE RESULTS HERE
~~~
- Update `master`:
  - On Github, click "Compare and Pull request for jca/vX.Y.Z"
  - Submit PR