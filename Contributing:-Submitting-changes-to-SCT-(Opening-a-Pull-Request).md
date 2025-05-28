Thank you so much for wanting to contribute to Spinal Cord Toolbox! :hearts:

This page will help you prepare your changes for submission to the SCT code repository. It will provide instructions on how to best use Git and GitHub, as well as how to structure your changes to make them easy for us to review and accept.

> [!IMPORTANT]
> * For **outside contributors**, please make any changes on a [**fork**](https://docs.github.com/en/pull-requests/collaborating-with-pull-requests/working-with-forks/fork-a-repo) of the `spinalcordtoolbox` repository. 
> * For **students or employees of the NeuroPoly laboratory**, you will be granted the required permissions to work directly on the main `spinalcordtoolbox` repository.

> [!NOTE]
> * If you're making a **small change** (e.g. fixing a typo, updating a URL, etc.), many of the following steps can be done [entirely from the GitHub web interface](https://coderefinery.github.io/github-without-command-line/contributing/#step-2-submit-a-small-change-via-the-web-interface-as-collaborator). This can save you time, as you won't have to do any "local development" (downloading the repository, pushing/pulling changes, etc.) 
> * However, if you plan to **modify SCT's code**, we strongly recommend that you [**Set Up a Local Development Environment**](https://github.com/spinalcordtoolbox/spinalcordtoolbox/wiki/Contributing%3A-Installing-SCT-for-development) before proceeding.

## Table of Contents

This guide is broken down into the following sections:

> 1. [**Branches**](#part-1-branches)
>    - 1.1 [Naming your branch](#11-naming-your-branch)
>    - 1.2 [Making good commits](#12-making-good-commits)
>    - 1.3 [Fixing up commits](#fixing-up-commits)
>    - 1.4 [Pushing your branch](#pushing-your-branch)
>    - 1.5 [Is anything missing?](#is-anything-missing)
>
> 2. [**Pull requests**](#part-2-pull-requests)
>    - 2.1 [Picking a title](#picking-a-title)
>    - 2.2 [Writing a good description](#writing-a-good-description)
>    - 2.3 [Adding proper labels](#adding-proper-labels)
>    - 2.4 [Working with reviewers](#working-with-reviewers)

We appreciate your time and care in reading these points! They help to save time, avoid unnecessary corrections, and make everyone's life a little easier. :slightly_smiling_face: 

## Part 1: Branches

Note: This section assumes that you have cloned the `spinalcordtoolbox` repository locally, that you have opened a terminal windows and `cd`'d into the repository folder, and that you are starting on the `master` branch (`git checkout master && git pull`). 

### 1.1 Naming your branch

You can create a branch using the command `git checkout -b {branch_name}`. We recommend using following the naming format:

```bash
# template
{INITIALS}/{ISSUE_NUMBER}_{SHORT-TEXT-DESCRIPTION}

# example
jn/4905_debug-windows-dll-issues
```

This serves several purposes:

- Using your initials followed by a slash will allow IDEs to collapse branches into subfolders. This allows developers to view all of the branches related to a single person:

    ![image](https://github.com/user-attachments/assets/6c0add0a-1e27-48f1-8dd1-549524f93492)
- Including the issue number will help when opening a pull request. Pull requests should include the issue number in their description, so you won't have to remember the issue number when writing the description -- it will be right there in the branch name.

### 1.2 Making good commits

Below are some guidelines that will help create easy-to-review commits.

#### 1.2.1 Atomic commits

Please make sure to write small, atomic commits. This means that each commit should contain only a single focused change, so that each commit can be read individually (one by one) to understand the pull request 

If you have made several changes and forgot to commit them one by one, please use your IDE's "partial commit" tools. For example, in PyCharm, you can open a file's "diff" and [unselect changes](https://www.jetbrains.com/guide/tips/partial-commit/). This will allow you to split your changes up into several small commits.

#### 1.2.2 Avoid irrelevant changes and noise

"Noise" changes are changes that distract from the main goal of the pull request. For example, if an empty new line is added or removed, there will be an extra "diff" in the pull request window:

![image](https://github.com/user-attachments/assets/8697e9ff-6243-4a77-b478-6263ffdcf6c8)

It can be tempting to "clean up" the code that is nearby the code you are changing. Please practice holding back that impulse, and leave existing code alone if it isn't relevant to the issue or feature you are solving. 

#### 1.2.3 Linting your code _before_ pushing it

SCT's pull requests run a "linting" style check on your code after the commits are submitted. If you want to avoid potential errors on your pull request, you can apply the same check locally, and fix errors before they are sumitted.

To do this manually, you can install `flake8` on your system, then run `flake8` in the SCT repository. If you want to run this check automatically every time you commit, please follow [this guide](https://github.com/spinalcordtoolbox/spinalcordtoolbox/wiki/Contributing%3A-Installing-SCT-for-development#step-5-linting-automatically).

#### 1.2.4 Writing good commit messages

- **Line length**: There are many recommendations for how long a commit message should be. SCT prioritizes how commits should look on GitHub, so please limit the "commit message" to 70 characters, and the "extended commit message" to 110 characters.
- **Filename**: (Optional) If you append the filename to the start of your commit message (e.g. "`studies.rst`: Blah blah..."), it can help make it easier to skim through large PRs and find the commits that affect specific files. 
- **Imperative mood**: Please use the English grammar technique "imperative mood". This means using words like "Add types to..." and "Fix bug in..." rather than "Added types to..." or "Fixed bug in...".
- **Extended commit message**: Please use the extra room in a commit message to add extra details to a commit. This could include any information that is not included in the code itself, for example: Reasons why you made a specific change, alternatives you considered, anything you're unsure of, notes and details.

### 1.3 Fixing up commits

> [!WARNING]
> If you have already opened a PR, and a reviewer has already checked out your code, then we recommend skipping this section. Modifying commits after they have been reviewed can cause conflicts.
>
> However, if a reviewer has not looked at your code yet, you are safe to fix up your commit.

If you made a commit that you are unhappy with (bad description, noise changes, wrong logic, etc.), then that's OK. Instead of pushing multiple commits in a row ("fix last commit", "fix typo", etc.), you can instead "fix up" your commits.

There are several ways to do this:

- Using the `--amend` flag to update the last commit you made.
- Using `git rebase -i`. This is a powerful tool that allows you to rearrange, merge, 
  The most useful parts of this "interactive rebase" mode are:
   - `fixup`: Merge the contents of one commit into another commit.
   - `edit`: Go back in time and `--amend` an older commit.

> [!NOTE]
> If you have already pushed your changes to a "remote branch", you will need to "force push" (`git push --force`) to forcefully update the remote branch.

## Part 2: Pull requests

### 2.1 Picking a title
### 2.2 Writing a good description
### 2.3 Adding proper labels
### 2.4 Working with reviewers