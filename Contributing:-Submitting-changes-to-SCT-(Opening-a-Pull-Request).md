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
>    - 1.3 [Fixing up commits](#13-fixing-up-commits)
>    - 1.4 [Pushing your branch](#14-pushing-your-branch)
> 2. [**Pull requests**](#part-2-pull-requests)
>    - 2.1 [Picking a title](#21-picking-a-title)
>    - 2.2 [Writing a good description](#22-writing-a-good-description)
>    - 2.3 [Filling out the PR sidebar (labels, milestone, reviewers)](#23-filling-the-pr-sidebar)
>    - 2.4 [Checking the automated tests](#24-checking-the-automated-tests)
>    - 2.5 [Responding to feedback](#25-responding-to-feedback)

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
- Including the issue number will help when opening a pull request. Pull requests must mention the issue number in their description ("`Fixes #XXXX`"). By including the number in your branch name, you won't have to remember the issue number when writing the description -- it will be right there! :) 

    ![image](https://github.com/user-attachments/assets/eeb5b07f-8e25-45e6-9774-da83bc9a29cf)

### 1.2 Making good commits

Below are some guidelines that will help create easy-to-review commits.

#### 1.2.1 Atomic commits

Please make sure to write small, atomic commits. This means that each commit should serve a single purpose (i.e. a collection of closely-related changes). This allows reviewers to read each commit individually (one by one) to understand the pull request.

If you have made several unrelated changes and forgot to split them up into multiple commits, please use your IDE's "partial commit" tools. For example, in PyCharm, you can open a file's "diff" and [unselect changes](https://www.jetbrains.com/guide/tips/partial-commit/). This will allow you to select individual lines of code to combine into several small commits.

![image](https://github.com/user-attachments/assets/233609fa-f740-4863-a7a2-de5ef516fe59)

#### 1.2.2 Avoid irrelevant changes and noise

"Noise" changes are changes that distract from the main goal of the pull request. For example, if an empty new line is added or removed, there will be an extra "diff" in the pull request window.

To catch these noise changes, you should do a quick self-review of your own PR every time you push new changes. You should ask yourself: 

- Did I mean to make all of these changes? 
- Are all of these changes suitable to be looked at by a reviewer?

If there are noise changes in your PR, then the reviewer will have to spend more time reviewing your PR and spend more time/energy thinking about the changes. So, it is usually better to try keep the diff small and simple when possible.

![image](https://github.com/user-attachments/assets/8697e9ff-6243-4a77-b478-6263ffdcf6c8)

#### 1.2.3 Linting your code _before_ pushing it

SCT's pull requests run a "linting" style check on your code after the commits are submitted. If you want to avoid potential errors on your pull request, you can apply the same check locally, and fix errors before they are submitted.

To do this manually, you can install `flake8` on your system, then run `flake8` in the SCT repository. If you want to run this check automatically every time you commit, please follow [this guide](https://github.com/spinalcordtoolbox/spinalcordtoolbox/wiki/Contributing%3A-Installing-SCT-for-development#step-5-linting-automatically).

![image](https://github.com/user-attachments/assets/e3356821-06c9-4c2e-aa71-a0ff4ef20d10)

#### 1.2.4 Writing good commit messages

- **Line length**: There are many recommendations for how long a commit message should be. SCT prioritizes how commits should look on GitHub, so please limit the "commit message" to 70 characters, and the "extended commit message" to 110 characters. Doing so will prevent commits from exceeding GitHub's own line length limits on the GitHub webpage.
- **Filename**: (Optional) If you append the filename to the start of your commit message (e.g. "`studies.rst`: Blah blah..."), it can help make it easier to skim through large PRs and find the commits that affect specific files. 
- **Imperative mood**: Please use the English grammar technique "imperative mood". This means using words like "Add types to..." and "Fix bug in..." rather than "Added types to..." or "Fixed bug in...".
- **Extended commit message**: Please use the extra room in a commit message to add extra details to a commit. This could include any information that is not included in the code itself, for example: Reasons why you made a specific change, alternatives you considered, anything you're unsure of, notes and details.

To help with this, you can use a [template commit message](https://gist.github.com/lisawolderiksen/a7b99d94c92c6671181611be1641c733#git-configuration):

```bash

# ↑ ----------------------------------------------------------- 70 → █

# ↓ -------------------------------------------------------------------------------------------------- 110 → █

## Context:      Why was the change needed?
## Purpose:      What is the change supposed to accomplish?
## Alternatives: Why did you choose this specific implementation vs. others?
```

### 1.3 Fixing up commits

If you made a commit that you are unhappy with (bad description, noise changes, wrong logic, etc.), then that's OK. Instead of pushing multiple commits in a row ("fix last commit", "fix typo", etc.), you can instead "fix up" your commits.

There are several ways to do this:

- Using the `--amend` flag to update the last commit you made.
- Using [`git rebase --interactive`](https://about.gitlab.com/blog/2020/11/23/keep-git-history-clean-with-interactive-rebase/). This is a powerful tool that allows you to rearrange, merge, and correct existing commits.
  The most useful parts of this "interactive rebase" mode are:
   - `fixup`: Merge the contents of one commit into another commit.
   - `edit`: Go back in time and `--amend` an older commit.

> [!WARNING]
> If you have already opened a PR, and a reviewer has already checked out your code, then we recommend skipping this section. Modifying commits after they have been reviewed can cause conflicts. This is because you will need to "force push" (`git push --force`) to forcefully update the remote branch, which can cause discrepancies between your version of the code, and the reviewer's local version of the code.
>
> However, if a reviewer has not looked at your code yet, it is perfectly safe to fix up your commit and force push afterwards.

### 1.4 Pushing your branch

If you are making changes on your working machine, you will need to create a matching branch called a "remote tracking branch" in the remote repository (e.g. your fork). You can do this by running the following command:

```
git push -u origin <branch>
```

You will only need to do this once. Afterwards, you can `git push` (or `git push --force`) like normal.

## Part 2: Pull requests

Once your branch is ready, and has been pushed to the remote repository (e.g. your fork), you can open up the repo in your web browser, and GitHub will display a dialogue for opening a Pull Request:

![image](https://github.com/user-attachments/assets/1d65306d-d35c-40ba-9ee8-e5041a544e6c)

Clicking on this will start the "Open a Pull Request" page, where you can begin drafting your pull request:

![image](https://github.com/user-attachments/assets/ed6dfc4a-83f7-47e0-94db-066f826c9c83)

### 2.1 Picking a title

PR titles should largely follow the same guidelines as commit messages (imperative mood, 70 characters, etc.).

However, PR titles are also used to automatically generate SCT's [changelog](https://github.com/spinalcordtoolbox/spinalcordtoolbox/blob/master/CHANGES.md), so they should also follow the guidelines written [here](https://github.com/spinalcordtoolbox/spinalcordtoolbox/wiki/Packaging%3A-How-to-create-a-new-SCT-release#step-1-updating-the-changelog):

> **Titles**: Make sure that PR titles are informative, and that they don't contain any redundant info (SCT function names, periods, etc.).
>
> For example, a PR titled "Add `single` method to sct_compute_snr." that is also tagged with the "`sct_compute_snr`" label will come out looking like this in the changelog: 
>
> ```
> **sct_compute_snr**: Add `single` method to sct_compute_snr..
> ```
>
> To prevent this, you can rewrite the title to use more general terms, such as "Add `single` method for computing SNR" (without the period).

### 2.2 Writing a good description

PR descriptions should generally provide the following information:

- **Context:** Information that a reviewer would need to know to understand the issue (e.g. a description of the bug, any related changes that caused the bug, etc.)
- **Summary:** A clear overview of the changes within the PR.
- **Alternate approaches:** Anything else you considered as an alternative to fixing the issue.
- **How to test the PR:** If the bug requires sample data and commands in order to reproduce the bug, provide those as well. If you have written a test for the PR, make sure that it fails (without your fix) but passes (with your fix), so that reviewers can see the difference in behavior.
- **Related issues/PRs**: This is very important. At the bare minimum, please add a "Fixes Issue #1234" at the bottom of the PR description. 
 
### 2.3 Filling the PR Sidebar

Once the PR title and description are written, you should make sure to also fill out the sidebar on the PR.

#### 2.3.1 Reviewers

Reviewers indicate who is expected to provide feedback on the pull request. Review requests also help when tracking your global contributions, as all PRs with requested reviews will show here: https://github.com/pulls/review-requested

Feel free to request a review from both @joshuacwnewton and @mguaypaq.

<img width="313" height="211" alt="image" src="https://github.com/user-attachments/assets/8f69d86d-089e-47e1-92b0-7b3f3a61be52" />

#### 2.3.2 Assignees

Assignees indicate who is responsible for updating the pull request in response to feedback. Assignment also helps when tracking your global contributions, as all assigned PRs will show here: https://github.com/pulls/assigned

Please assign yourself. However, if you are busy, please let us know and we will assign someone else.

![image](https://github.com/user-attachments/assets/f2717090-2164-4c12-ba67-e71e05d3a380)


#### 2.3.3 Labels

PRs should include the following labels:

- **EXACTLY ONE** "dark purple" label such as `Bug`, `Feature`, `Enhancement`, `CI`, and `Installation`. (This will be used to assign a category to the pull request in the Changelog.)
- **ONE OR MORE** "light purple" labels, which cover all of the different SCT scripts (`sct_deepseg`, `sct_label_vertebrae`, etc.) as well as the API functions.

![labels](https://github.com/user-attachments/assets/530578ed-aab8-4b76-bbcc-c6d247038aa1)

Optionally, you can also include other labels such as `user-requested` (for issues reported on the SCT forum), `upstream` (for issues that stem from one of SCT's dependencies), or `OS: macOS/Ubuntu/Windows` (for issues that affect a specific OS).

![image](https://github.com/user-attachments/assets/21d83853-7dc2-4986-8588-a382fa3d3a43)

#### 2.3.4 Milestone

Typically, there will be 1-2 numbered milestones (e.g. 7.0, 7.1, 7.2, etc.) available to choose from. Choose the numbered milestone that is closest to today's date.

Alternatively, in some cases, you may want to choose a "special" milestone:

- [**Sub PR**](https://github.com/spinalcordtoolbox/spinalcordtoolbox/milestone/60): Use this milestone for PRs that got merged into another PR.
- [**Closed PR**](https://github.com/spinalcordtoolbox/spinalcordtoolbox/milestone/61): Use this milestone is for PRs that were never merged to master.

Assigning either of these milestones will help to avoid having the PR show up in the list of "PRs with no milestones", saving some work when creating a release.

![image](https://github.com/user-attachments/assets/6fb59b33-0a1d-4d7a-a142-b9024213631b)

#### 2.3.5 Development

Make sure that your PR closes an issue. If there is no issue to close, then that is OK, but in the future please try to remember to open an issue before opening a PR.

![image](https://github.com/user-attachments/assets/c61b815b-fe62-4672-95ab-4a5b058aedb0)

### 2.4 Checking the automated tests

Once you have all of the details ready, you can open your PR. However, after you do so, please wait a moment and check the status of our automated tests. If your PR results in a test failure ( :x: ), please double-check the failure by scrolling to the bottom of your PR and checking on "Details":

![image](https://github.com/user-attachments/assets/d38e5389-f18c-4fca-ab6a-53956f3d3b43)

Once you know what the issue is, please try to fix it on your own if you can, that way you save reviewers some time and effort. 

If you really get stuck, then that's okay. Just review your own PR asking for help, and one of the reviewers will provide guidance on how to fix the issue. You can review your own PR by going to the "Files Changed" tab on your PR, then selecting the relevant file and clicking the :speech_balloon: button. Then, once you've written your comment, click "Add single comment".

![image](https://github.com/user-attachments/assets/a9ebd26e-67fa-495d-8696-f5e62de154f9)

![image](https://github.com/user-attachments/assets/a4eca958-d17c-45a0-b60b-a6fd33801f11)

#### Draft PRs

If you need some extra time to fix the issues, and wish to temporarily delay any reviews, please mark your PR as "Draft":

![image](https://github.com/user-attachments/assets/d345c907-975d-4a9e-953a-9073635cebaa)

This will signal to reviewers that your PR is not yet ready for review.

### 2.5 Responding to Feedback

Once you have requested a review and a reviewer has given some feedback, please address each piece of feedback by either pushing a new commit (one per conversation), or by discussing the feedback with the reviewer if you have questions/concerns/etc.

After you push fixes, it is good etiquette to leave a note for the reviewer:

- Scroll down to the bottom of your PR, then copy the link to one of your commits.

  <img width="319" height="226" alt="image" src="https://github.com/user-attachments/assets/a3e29660-30e3-41db-819f-c914f2be80f5" />

- Find the conversation with the feedback associated with that commit.
- Comment "Addressed by <LINK>" and paste the link to your commit.
- Mark the conversation as resolved.

  <img width="545" height="335" alt="image" src="https://github.com/user-attachments/assets/119d0d08-10cf-41cd-b00e-42f0b669fc49" />

This helps the reviewer understand which conversations have been addressed, and which conversations have not been done yet. It also helps the reviewer find the commits for each conversation.

