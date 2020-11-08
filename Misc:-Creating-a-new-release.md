### Checklist for creating a new release

- Make sure to create a **milestone** for the new release and to include it in all relevant PRs.
- Make sure that PRs [labels](https://github.com/neuropoly/spinalcordtoolbox/blob/master/CONTRIBUTING.rst#other-pr-fields) are correct.
- Start off from latest master branch: `git checkout master; git pull`
- Create and switch to temp branch: `git checkout -b jca/vX.Y.Z`
- `git clean -xdf`: Gets rid of all the files that are not part of the git repos, incl. the ones in .gitignore (that's the "x" flag), so we get a "clean" build.
- Re-install SCT: `./install_sct` to make sure we use the latest Python's module (for testing)
- Test the `batch_processing.sh` from an Ubuntu station (for consistency across releases) and make sure the numerical outputs as well as the fsleyes outputs are good.
  - **Important:** Keep these results accessible for copy/pasting later.
- Update `CHANGES.md` by running the following command (you need to install [changelog](https://github.com/neuropoly/changelog) first):
    ~~~
    changelog --update --name CHANGES.md neuropoly/spinalcordtoolbox
    ~~~
- Open PR to merge `jca/vX.Y.Z` --> `master`
- Once PR is merged: `git checkout master; git pull`

**On the release branch**
- `git checkout release`
- Merge the latest work into the release branch `git merge --no-ff master`
  - Note: the `git merge --ff-only master` will merge master on the release branch, and `--ff-only` will copying commits to release without doing any modifications during the merge.
- Freeze the requirements:
    ~~~
    source ${SCT_DIR}/python/etc/profile.d/conda.sh
    conda activate venv_sct
    pip freeze > requirements-freeze.txt
    conda deactivate
    ~~~
- Edit the generated `requirements-freeze.txt` file:
  - Remove the line that says: `-e git+https://github.com/neuropoly/spinalcordtoolbox.git@...`
  - Manually-copy the platform-dependent lines (related to Pytorch) from `requirements.txt` to `requirements-freeze.txt`, to avoid [this issue](https://github.com/neuropoly/spinalcordtoolbox/issues/2745). Example of lines:
    ~~~
    -f https://download.pytorch.org/whl/cpu/torch_stable.html
    torch==1.5.0+cpu; sys_platform != "darwin"
    torch==1.5.0; sys_platform == "darwin"
    torchvision==0.6.0+cpu; sys_platform != "darwin"
    torchvision==0.6.0; sys_platform == "darwin"
    ~~~
- Commit the updated `requirements-freeze.txt`
- Edit version.txt (example: 3.0.1), then commit
- push to origin/release
- Wait for Travis to [pass on `release`](https://travis-ci.org/github/neuropoly/spinalcordtoolbox/branches).
  - Travis does an exhaustive test on all supported platforms
  - If you discover bugs, fix them under `jca/X.Y.Z` branch

**Steps on Github**
- On [GitHub/releases](https://github.com/neuropoly/spinalcordtoolbox/releases): create new release (new tag will be created automatically)
  - **IMPORTANT**: Tag follows the following convention: MAJOR.MINOR.PATCH. Example: 3.0.1
  - **IMPORTANT**: choose Target: `release`
  - Name of release: "SCT vX.Y.Z"
  - Description: Copy/paste the following:

    ~~~
    [Release notes and Changelog](https://github.com/neuropoly/spinalcordtoolbox/blob/release/CHANGES.md)
    
    Results of `batch_processing.sh`:
    COPY/PASTE RESULTS HERE
    ~~~

- Advertise new release:
  - http://forum.spinalcordmri.org/c/sct
  - Link to Forum post on Slack Spinal Cord MRI + Mattermost BrainHack
  - [neurostar.org](https://neurostars.org/t/spinal-cord-toolbox-sct-new-release-v5-0-0/17398)

### Convention for naming releases

SCT versioning uses the following convention: MAJOR.MINOR.PATCH, where:
- PATCH version when there are backwards-compatible bug fixes or enhancements, without alteration to Python's modules or data/binaries.
- MINOR version when there are minor API changes or new functionality in a backwards-compatible manner, or when there are alteration to Python's modules or data/binaries (which requires to re-run SCT installer for people working on the dev version),
- MAJOR version when there are major incompatible API changes,

Beta releases follow the following convention:
- MAJOR.MINOR.PATCH-beta.x (with x = 0, 1, 2, etc.)

SCT stable version is indicated in the file **version.txt**. For development version (on master), the version is "dev".
