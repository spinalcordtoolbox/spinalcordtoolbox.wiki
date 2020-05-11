### Checklist for creating a new release
- Make sure to create a **milestone** for the new release and to include it in all relevant PRs.
- Make sure that PRs [labels](https://github.com/neuropoly/spinalcordtoolbox/blob/master/CONTRIBUTING.rst#other-pr-fields) are correct.
- Merge the latest work into the release branch `git checkout release; git merge --ff-only master`
- Re-install SCT: `./install_sct` to make sure we use the latest Python's module (for testing and for the pip freeze)
- Freeze the requirements:
    ~~~
    source ${SCT_DIR}/python/etc/profile.d/conda.sh
    conda activate venv_sct
    pip freeze > requirements-freeze.txt
    conda deactivate
    ~~~
- Edit the generated file and remove the line that says: `-e git+https://github.com/neuropoly/spinalcordtoolbox.git@...`
- Commit the updated `requirements-freeze.txt`
- Test the `batch_processing.sh` from an Ubuntu station (for consistency across releases) and make sure the numerical outputs as well as the fsleyes outputs are good.
- Update `CHANGES.md` by running the following commands and then copy/pasting the content of the output file `changelogXXX.md`
    ~~~
    $SCT_DIR/python/bin/python $SCT_DIR/install/sct_changelog.py
    ~~~
- Commit+push to `release` (Commit message: CHANGES.md: Updated for XXX)
  - this is now a release candidate
- Test the release
  - `git clean -xdi`
  - `./install_sct`
  - run `batch_processing.sh`
  - OPTIONAL: test course material:
    ~~~
    sct_download_data -d sct_course-beijing19
    cd sct_course-beijing19/multi_subject
    chmod 775 *
    sct_run_batch parameters.sh process_data.sh
    ~~~
  - Wait for Travis to pass on `release`.
    - Travis does an exhaustive test on all supported platforms
- Bug fix `release` until it passes all local tests and on Travis.
  - each commit to `release` is a new release candidate
- Edit version.txt (example: 3.0.1), commit, then push

- On [GitHub/releases](https://github.com/neuropoly/spinalcordtoolbox/releases): create new release (new tag will be created automatically)
  - **IMPORTANT**: Tag follows the following convention: MAJOR.MINOR.PATCH. Example: 3.0.1
  - **IMPORTANT**: choose Target: `release`
  - Name of release: "SCT vX.Y.Z"
  - Description: Copy/paste the following:

    ~~~
    [Release notes and Changelog](https://github.com/neuropoly/spinalcordtoolbox/blob/release/CHANGES.md)
    
    Results of `batch_processing.sh` (ran on Abbey/Ubuntu 16.04):
    COPY/PASTE RESULTS HERE
    ~~~
- Pull bugfixes and release notes back into `master`:
  - On Github, click "Compare and Pull request for `release`"
  - Submit PR
- Advertise new release:
  - http://forum.spinalcordmri.org/c/sct
  - Link to Forum post on Slack Spinal Cord MRI + Mattermost BrainHack
### Convention for naming releases

SCT versioning uses the following convention: MAJOR.MINOR.PATCH, where:
- PATCH version when there are backwards-compatible bug fixes or enhancements, without alteration to Python's modules or data/binaries.
- MINOR version when there are minor API changes or new functionality in a backwards-compatible manner, or when there are alteration to Python's modules or data/binaries (which requires to re-run SCT installer for people working on the dev version),
- MAJOR version when there are major incompatible API changes,

Beta releases follow the following convention:
- MAJOR.MINOR.PATCH-beta.x (with x = 0, 1, 2, etc.)

SCT stable version is indicated in the file **version.txt**. For development version (on master), the version is "dev".
