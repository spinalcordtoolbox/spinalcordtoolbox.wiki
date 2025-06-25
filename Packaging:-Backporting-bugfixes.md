# Summary of backported changes 

NeuroPoly will occasionally amend existing versions of SCT if issues occur that affect the installation of the software. Thus, this page documents all changes that have been made to SCT versions after they have been released.

> [!IMPORTANT]
> In August 2024, the "Anaconda" package manager changed its licensing terms, causing concern and distress within the Python scientific research ecosystem. ([More information here.](https://mivegec.pages.ird.fr/dainat/malbec-fix-conda-licensing-issues/en/))
>
> As a result, NeuroPoly has decided to update all older versions of SCT to use "Miniforge" instead of "Miniconda", as well as banning the Anaconda `defaults` channel, in order to address potential licensing issues stemming from the use of Anaconda packages. 

## 7.0

> - **2025-04-24**: Initial release.
> - **2025-04-25**: Move `graymatter` model to `gray_matter` group in `sct_deepseg -h` ([#4868](https://github.com/spinalcordtoolbox/spinalcordtoolbox/issues/4868)) 
> - **2025-05-08**: Fix QC report bugs on Chrome due to non-unique row identifiers. [View pull request](https://github.com/spinalcordtoolbox/spinalcordtoolbox/pull/4892)
> - **2025-05-08**: Update `rootlets` model to r20250318 (improved for MP2RAGE images). [View pull request](https://github.com/spinalcordtoolbox/spinalcordtoolbox/pull/4895)

## 6.5

> - **2024-12-03**: Initial release.
> - **2024-12-12**: Remove hardcoded `num_workers=8` that may crash older machines. ([#4750](https://github.com/spinalcordtoolbox/spinalcordtoolbox/issues/4750))
> - **2025-02-03**: Limit the version of `torch` to `<2.6` ([#4775](https://github.com/spinalcordtoolbox/spinalcordtoolbox/issues/4775))
> - **2025-02-25**: Freeze the versions of `pip`, `setuptools`, `packaging`, and `wheel` ([#4696](https://github.com/spinalcordtoolbox/spinalcordtoolbox/issues/4696))
> - **2025-02-25**: Update package manager from Miniconda to Miniforge to address licensing concerns ([#4670](https://github.com/spinalcordtoolbox/spinalcordtoolbox/issues/4670))

## 6.4

> - **2024-08-08**: Initial release.
> - **2024-10-02**: Update EPI cord segmentation model to include missing folder ([#4614](https://github.com/spinalcordtoolbox/spinalcordtoolbox/issues/4614))
> - **2024-10-02**: Fix incorrectly lazy-loaded `dipy` imports ([#4636](https://github.com/spinalcordtoolbox/spinalcordtoolbox/issues/4636))
> - **2025-02-03**: Limit the version of `torch` to `<2.6` ([#4775](https://github.com/spinalcordtoolbox/spinalcordtoolbox/issues/4775))
> - **2025-02-25**: Freeze the versions of `pip`, `setuptools`, `packaging`, and `wheel` ([#4696](https://github.com/spinalcordtoolbox/spinalcordtoolbox/issues/4696))
> - **2025-02-25**: Update package manager from Miniconda to Miniforge to address licensing concerns ([#4670](https://github.com/spinalcordtoolbox/spinalcordtoolbox/issues/4670))

## 6.3

> - **2024-04-26**: Initial release.
> - **2025-02-25**: Freeze the versions of `pip`, `setuptools`, `packaging`, and `wheel` ([#4696](https://github.com/spinalcordtoolbox/spinalcordtoolbox/issues/4696))
> - **2025-02-25**: Update package manager from Miniconda to Miniforge to address licensing concerns ([#4670](https://github.com/spinalcordtoolbox/spinalcordtoolbox/issues/4670))

## 6.2

> - **2024-02-24**: Initial release.
> - **2025-02-25**: Freeze the versions of `pip`, `setuptools`, `packaging`, and `wheel` ([#4696](https://github.com/spinalcordtoolbox/spinalcordtoolbox/issues/4696))
> - **2025-02-25**: Update package manager from Miniconda to Miniforge to address licensing concerns ([#4670](https://github.com/spinalcordtoolbox/spinalcordtoolbox/issues/4670))

## 6.1

> - **2023-11-05**: Initial release.
> - **2025-02-25**: Freeze the versions of `pip`, `setuptools`, `packaging`, and `wheel` ([#4696](https://github.com/spinalcordtoolbox/spinalcordtoolbox/issues/4696))
> - **2025-02-25**: Update package manager from Miniconda to Miniforge to address licensing concerns ([#4670](https://github.com/spinalcordtoolbox/spinalcordtoolbox/issues/4670))

## 6.0

> - **2023-07-14**: Initial release.
> - **2025-02-25**: Freeze the versions of `pip`, `setuptools`, `packaging`, and `wheel` ([#4696](https://github.com/spinalcordtoolbox/spinalcordtoolbox/issues/4696))
> - **2025-02-25**: Update package manager from Miniconda to Miniforge to address licensing concerns ([#4670](https://github.com/spinalcordtoolbox/spinalcordtoolbox/issues/4670))

## 5.8

> - **2023-01-23**: Initial release.
> - **2023-02-17**: Remove unused `gm_model` from available downloads to prevent crash. ([#3994](https://github.com/spinalcordtoolbox/spinalcordtoolbox/issues/3994)) 
> - **2023-07-19**: Update `ivadomed` package to address crash in `sct_deepseg`. ([#4148](https://github.com/spinalcordtoolbox/spinalcordtoolbox/issues/4148))
> - **2023-07-19**: Fix improper submodule access causing crash in `sct_deepseg`. ([#3972](https://github.com/spinalcordtoolbox/spinalcordtoolbox/issues/3972)) 
> - **2025-02-25**: Freeze the versions of `pip`, `setuptools`, `packaging`, and `wheel` ([#4696](https://github.com/spinalcordtoolbox/spinalcordtoolbox/issues/4696))
> - **2025-02-25**: Update package manager from Miniconda to Miniforge to address licensing concerns ([#4670](https://github.com/spinalcordtoolbox/spinalcordtoolbox/issues/4670))

## 5.7

> - **2022-07-26**: Initial release.
> - **2025-02-25**: Freeze the versions of `pip`, `setuptools`, `packaging`, and `wheel` ([#4696](https://github.com/spinalcordtoolbox/spinalcordtoolbox/issues/4696))
> - **2025-02-25**: Update package manager from Miniconda to Miniforge to address licensing concerns ([#4670](https://github.com/spinalcordtoolbox/spinalcordtoolbox/issues/4670))

## 5.6

> - **2022-04-29**: Initial release.
> - **2025-02-25**: Freeze the versions of `pip`, `setuptools`, `packaging`, and `wheel` ([#4696](https://github.com/spinalcordtoolbox/spinalcordtoolbox/issues/4696))
> - **2025-02-25**: Update package manager from Miniconda to Miniforge to address licensing concerns ([#4670](https://github.com/spinalcordtoolbox/spinalcordtoolbox/issues/4670))

## 5.5

> - **2022-01-27**: Initial release.
> - **2025-02-25**: Freeze the versions of `pip`, `setuptools`, `packaging`, and `wheel` ([#4696](https://github.com/spinalcordtoolbox/spinalcordtoolbox/issues/4696))
> - **2025-02-25**: Update package manager from Miniconda to Miniforge to address licensing concerns ([#4670](https://github.com/spinalcordtoolbox/spinalcordtoolbox/issues/4670))

## 5.4

> - **2021-09-26**: Initial release.
> - **2021-11-11**: Fix connection issues when installing SCT on WSL2. ([#3571](https://github.com/spinalcordtoolbox/spinalcordtoolbox/issues/3571))
> - **2025-02-25**: Freeze the versions of `pip`, `setuptools`, `packaging`, and `wheel` ([#4696](https://github.com/spinalcordtoolbox/spinalcordtoolbox/issues/4696))
> - **2025-02-25**: Update package manager from Miniconda to Miniforge to address licensing concerns ([#4670](https://github.com/spinalcordtoolbox/spinalcordtoolbox/issues/4670))

## 5.3.0

> - **2021-04-25**: Initial release.
> - **2025-02-25**: Freeze the versions of `pip`, `setuptools`, `packaging`, and `wheel` ([#4696](https://github.com/spinalcordtoolbox/spinalcordtoolbox/issues/4696))
> - **2025-02-25**: Update package manager from Miniconda to Miniforge to address licensing concerns ([#4670](https://github.com/spinalcordtoolbox/spinalcordtoolbox/issues/4670))

## 5.2.0

> - **2021-02-24**: Initial release.
> - **2025-02-25**: Freeze the versions of `pip`, `setuptools`, `packaging`, and `wheel` ([#4696](https://github.com/spinalcordtoolbox/spinalcordtoolbox/issues/4696))
> - **2025-02-25**: Update package manager from Miniconda to Miniforge to address licensing concerns ([#4670](https://github.com/spinalcordtoolbox/spinalcordtoolbox/issues/4670))

## 5.1.0

> - **2021-01-23**: Initial release.
> - **2025-02-25**: Freeze the versions of `pip`, `setuptools`, `packaging`, and `wheel` ([#4696](https://github.com/spinalcordtoolbox/spinalcordtoolbox/issues/4696))
> - **2025-02-25**: Update package manager from Miniconda to Miniforge to address licensing concerns ([#4670](https://github.com/spinalcordtoolbox/spinalcordtoolbox/issues/4670))

----

## Developer guide: Backporting

The following sections describe the developer steps for backporting a bugfix to an older version of SCT.

> **Warning**: _Only_ backport fixes for bugs that affect the installation and usage of SCT. Do not backport any changes that could modify the behavior or results of SCT's processing. Users trust that results from a given release will always be reproducible, and SCT developers should work hard to preserve that trust.

## Why backport a fix? Why not issue a patch release?

SCT releases relatively infrequently (~4 times a year). We do this because our users incorporate SCT into their research and publications, and tend to stick with a single release version over the course of a project or study. This means that it isn't really beneficial to users to issue "patch releases", as users likely will not update unless they are starting an entirely new project (for fear of behavior changes). In fact, many of our users will stick with older/outdated versions of SCT, despite newer releases!

Still, sometimes a critical bug is discovered that affects an older version of SCT. (Critical bugs include installation issues that prevent SCT from being installed successfully.) In situations like these, it's worth quietly patching the release to ensure that the release can be installed correctly.

There have been 2 backports in SCT's history, both being installation-related issues:

- https://github.com/spinalcordtoolbox/spinalcordtoolbox/commit/b4c3df1451ea28812088ef6788746679664ee55f 
- https://github.com/spinalcordtoolbox/spinalcordtoolbox/commit/24f602b40754c7723de875c787e29644a204138d

Please make sure that any changes you backport are as minimal as the changes above.

## `git` steps for backporting a fix

Please follow the commands below to safely backport a fix:

```bash
# Replace '5.8' with the version you are trying to
export SCT_VERSION_TAG=5.8

# Get timestamp of previous tag
git checkout $SCT_VERSION_TAG
export GIT_COMMITTER_DATE="$(git show --format=%aD | head -1)" 
echo $GIT_COMMITTER_DATE # Wed, 30 Nov 2022 16:42:53 +0000
# GIT_COMMITTER DATE needs to be set for both the 'git commit' step and the 'git tag' step:
#   - 'git commit': If not tagged with an older date, then the "Source code" zip dates will be incorrect
#   - 'git tag': If not tagged with an older date, then the GitHub Release will not be ordered chronologically
# Note that even though we're using an older date for 1) the commit and 2) the tag, 
# the actual GitHub release will be reset to today's date.

# Identify the SHA1 hash of the fix you want to backport, then apply it
git cherry-pick 243df70fa6b3aa361a3281dda89534417ef6b546
# Modify the commit to reference the existing PR, as well as the new issue for the backport 
# This will also reset the date of the commit to the previous date of the old tag
git reset HEAD^
git add .
git commit -m "Backport fix from #3995" -m "Fixes #3994"
# Check the date of the previous commit to make sure "GIT_COMMITTER_DATE" worked correctly
git log 
# In case "GIT_COMMITTER_DATE" doesn't work, you can also change the date manually
git commit --amend --no-edit --date "$GIT_COMMITTER_DATE"

# Update and push tag
git tag -d $SCT_VERSION_TAG
git tag $SCT_VERSION_TAG
git push origin :$SCT_VERSION_TAG
git push origin $SCT_VERSION_TAG
git fetch --tags

# Unset the temporary environment variables to be safe
export GIT_COMMITTER_DATE=
export SCT_VERSION_TAG=
```

## `GitHub` steps for backporting a fix

### Publishing the draft release

Deleting and pushing the tag in this way will reset the release to "Draft". So, you will need to navigate to the [Releases page](https://github.com/spinalcordtoolbox/spinalcordtoolbox/releases), edit the draft release, and click "Publish". 

### Adding a note about the backport

One consequence of backporting a fix in this way is that the date of the release on GitHub will change. This is a good thing, and helps with transparency about modifications to existing releases. To further improve transparency, add a note to the top of the release explaining the changes that have been made:

> > **Note**: Version 5.8 of SCT was originally released on Nov 30, 2022. However, the release was then updated on Feb 17, 2023 to backport a fix for an installation related bug (https://github.com/spinalcordtoolbox/spinalcordtoolbox/commit/24f602b40754c7723de875c787e29644a204138d).

Once this note is added, you're done! :smile: 

----

## Developer guide: Backporting documentation changes

It is much easier to backport documentation changes, since SCT maintains [a `stable` documentation branch](https://github.com/spinalcordtoolbox/spinalcordtoolbox/wiki/Websites:-spinalcordtoolbox.com) that is easy to update in between releases. (There is no need to remake the release just to fix the documentation.)

## Developer guide: Backporting code changes

The following sections describe the developer steps for backporting a bugfix to an older version of SCT.

> **Warning**: _Only_ backport fixes for bugs that affect the installation and usage of SCT. Do not backport any changes that could modify the behavior or results of SCT's processing. Users trust that results from a given release will always be reproducible, and SCT developers should work hard to preserve that trust.

## Why backport a fix? Why not issue a patch release?

SCT releases relatively infrequently (~4 times a year). We do this because our users incorporate SCT into their research and publications, and tend to stick with a single release version over the course of a project or study. This means that it isn't really beneficial to users to issue "patch releases", as users likely will not update unless they are starting an entirely new project (for fear of behavior changes). In fact, many of our users will stick with older/outdated versions of SCT, despite newer releases!

Still, sometimes a critical bug is discovered that affects an older version of SCT. (Critical bugs include installation issues that prevent SCT from being installed successfully.) In situations like these, it's worth quietly patching the release to ensure that the release can be installed correctly.

## `git` steps for backporting a fix

Please follow the commands below to safely backport a fix:

```bash
# Replace '5.8' with the version you are trying to
export SCT_VERSION_TAG=5.8

# Get timestamp of previous tag
git checkout $SCT_VERSION_TAG
export GIT_COMMITTER_DATE="$(git show --format=%aD | head -1)" 
echo $GIT_COMMITTER_DATE # Wed, 30 Nov 2022 16:42:53 +0000
# GIT_COMMITTER DATE needs to be set for both the 'git commit' step and the 'git tag' step:
#   - 'git commit': If not tagged with an older date, then the "Source code" zip dates will be incorrect
#   - 'git tag': If not tagged with an older date, then the GitHub Release will not be ordered chronologically
# Note that even though we're using an older date for 1) the commit and 2) the tag, 
# the actual GitHub release will be reset to today's date.

# Identify the SHA1 hash of the fix you want to backport, then apply it
git cherry-pick 243df70fa6b3aa361a3281dda89534417ef6b546
# Modify the commit to reference the existing PR, as well as the new issue for the backport 
# This will also reset the date of the commit to the previous date of the old tag
git reset HEAD^
git add .
git commit -m "Backport fix from #3995" -m "Fixes #3994"
# Check the date of the previous commit to make sure "GIT_COMMITTER_DATE" worked correctly
git log 
# In case "GIT_COMMITTER_DATE" doesn't work, you can also change the date manually
git commit --amend --no-edit --date "$GIT_COMMITTER_DATE"

# Update and push tag
git tag -d $SCT_VERSION_TAG
git tag $SCT_VERSION_TAG
git push origin :$SCT_VERSION_TAG
git push origin $SCT_VERSION_TAG
git fetch --tags

# Unset the temporary environment variables to be safe
export GIT_COMMITTER_DATE=
export SCT_VERSION_TAG=
```

## `GitHub` steps for backporting a fix

### Publishing the draft release

Deleting and pushing the tag in this way will reset the release to "Draft". So, you will need to navigate to the [Releases page](https://github.com/spinalcordtoolbox/spinalcordtoolbox/releases), edit the draft release, and click "Publish". 

### Adding a note about the backport

One consequence of backporting a fix in this way is that the date of the release on GitHub will change. This is a good thing, and helps with transparency about modifications to existing releases. To further improve transparency, add a note to the top of the release explaining the changes that have been made:

> > **Note**: Version 5.8 of SCT was originally released on Nov 30, 2022. However, the release was then updated on Feb 17, 2023 to backport a fix for an installation related bug (https://github.com/spinalcordtoolbox/spinalcordtoolbox/commit/24f602b40754c7723de875c787e29644a204138d).

Once this note is added, you're done! :smile: 