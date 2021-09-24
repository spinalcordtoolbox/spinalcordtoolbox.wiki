## Step 1: Updating CHANGES.md with newest PRs

- Make sure to create a **milestone** for the new release and to include it in all relevant PRs. These are used to indicate which PRs should be included in the changelog. ([Helpful search filter](https://github.com/neuropoly/spinalcordtoolbox/pulls?q=is%3Apr+is%3Amerged+no%3Amilestone+merged%3A%3E%3D2020-11-13))

<details>
<summary> Aside: Convention for naming milestones/releases </summary>

-----
> When naming the milestone, SCT follows [Semantic Versioning](https://semver.org/), which uses the following convention: MAJOR.MINOR.PATCH, where:
> - PATCH version when there are backwards-compatible bug fixes or enhancements, without alteration to Python's modules or data/binaries.
> - MINOR version when there are minor API changes or new functionality in a backwards-compatible manner, or when there are alteration to Python's modules or data/binaries (which requires to re-run SCT installer for people working on the dev version),
> - MAJOR version when there are major incompatible API changes,
>
> Beta releases follow the following convention:
> - MAJOR.MINOR.PATCH-beta.x (with x = 0, 1, 2, etc.)
>
> SCT stable version is indicated in the file **version.txt**. For development version (on master), the version is "dev".# 
</details>

- Make sure that PRs [labels](https://github.com/neuropoly/spinalcordtoolbox/blob/master/CONTRIBUTING.rst#other-pr-fields) are correct. These are used to annotate PR entries in the changelog.
- Manually run the "[Update changelog and open a pull request](https://github.com/neuropoly/spinalcordtoolbox/actions/workflows/automate-changelog-PR.yml)" GitHub Actions workflow using the title of your milestone.

![Screenshot from 2021-04-25 14-27-42](https://user-images.githubusercontent.com/16181459/116004823-91a29a80-a5d2-11eb-964d-11ee77b4e6cb.png)

- Request a review to approve and merge the updated CHANGES.md file.

##  Step 2: Updating the release branch and creating a release

<TODO: Insert instructions for running new workflow

## Legacy steps: (Preserved while testing new automation workflow -- delete after confirmation that it works @joshuacwnewton)

Run the following steps locally to update the `release` branch

- `git checkout master && git pull` to fetch the update to `CHANGES.md` you completed earlier.
- `git checkout release`
- Merge the latest work into the release branch `git merge --no-ff master`
  - `--no-ff` ensures a merge commit is made. This keeps the history of our `release` branch clear and informative. The pros and cons of using `--no-ff` are discussed [in this StackOverflow thread](https://stackoverflow.com/questions/18126297/when-to-use-the-no-ff-merge-option-in-git)
- Generate a `requirements-freeze.txt` file using the `install/generate-requirements-freeze.sh` script in the SCT repo.
   - This script automates a few additional steps that we need to take beyond the usual `pip freeze > requirements.txt`.
- Commit the updated `requirements-freeze.txt`
- Edit version.txt (example: 3.0.1), then commit
- push to origin/release
- Wait for GitHub Actions to [pass on `release`](https://travis-ci.org/github/neuropoly/spinalcordtoolbox/branches).

## Step 3: Creating the release on GitHub

- On [GitHub/releases](https://github.com/neuropoly/spinalcordtoolbox/releases): create new release (new tag will be created automatically)
  * Tag: Same as milestone (`X.Y.Z`).
  * Release title: "SCT vX.Y.Z". (So, version 5.3.0 would have the title "SCT v5.3.0".)
  * Description: Copy/paste the following:

    ~~~
    Notable changes for vX.Y.Z include:
      - Summarize the most important changes here.
      - And here.
      - etc.

    [Release notes and Changelog](https://github.com/spinalcordtoolbox/spinalcordtoolbox/blob/release/CHANGES.md)
    
    Results of `batch_processing.sh`:
    COPY/PASTE RESULTS HERE
    ~~~
  - (Note: You can copy the results from the latest run of the [Test batch_processing.sh](https://github.com/neuropoly/spinalcordtoolbox/actions/workflows/test-batch-processing.yml) CI workflow.)

## Step 4: Advertise the new release

#### Forums

  - http://forum.spinalcordmri.org/c/sct

<details>
<summary> SCT forum post template </summary>

```markdown
# ➤ New release: SCT vX.Y.Z

Dear SCT users,

We are happy to announce the release of [SCT vX.Y.Z](https://github.com/neuropoly/spinalcordtoolbox/releases/tag/X.Y.Z). 🎉

Outstanding changes for this MAJOR/MINOR/PATCH release include:

* 

For a detailed list of changes to the release, click [here](https://spinalcordtoolbox.com/en/latest/dev_section/CHANGES.html).

For installation instructions, click [here](https://spinalcordtoolbox.com/en/latest/user_section/installation.html).

If you have any questions or feature requests, please post in this forum.

Happy processing!

The Spinal Cord Toolbox Team
```
</details>

  - https://neurostars.org/c/announcements/6

<details>
<summary> Neurostars forum post template </summary>

```markdown
# Spinal Cord Toolbox (SCT) - New release vX.Y.Z 

Dear neuroimaging community,

We are happy to announce the release of [SCT vX.Y.Z](https://github.com/neuropoly/spinalcordtoolbox/releases/tag/X.Y.Z).

Outstanding changes for this MAJOR/MINOR/PATCH release include:

* 

For a detailed list of changes to the release, click [here](https://spinalcordtoolbox.com/en/latest/dev_section/CHANGES.html).

For installation instructions, click [here](https://spinalcordtoolbox.com/en/latest/user_section/installation.html).

If you have any questions or feature requests, please post in the [SCT forum](http://forum.spinalcordmri.org/c/sct).

Happy processing!

The Spinal Cord Toolbox Team
```
</details>

#### Twitter

  - Twitter [@SpinalToolbox](https://twitter.com/SpinalToolbox)

<details> 
<summary> Twitter post template </summary>

```
We are happy to announce that a new version of SCT (vX.Y.Z) has been released! 🎉

Check out our announcement on @INCForg's @neuroquestion forum: https://neurostars.org/t/spinal-cord-toolbox-sct-new-release-vX-Y-Z 
```
</details>

#### Slack channels

  - https://mattermost.brainhack.org/
  - https://spinalcordmri.slack.com/

<details>
<summary> Slack message template </summary>

```
We are happy to announce that a new version of SCT (vX.Y.Z) has been released! 🎉 

Check out our announcement on SCT's forum: https://forum.spinalcordmri.org/t/new-release-sct-vX-Y-Z
```
</details>
