## Overview

SCT currently uses [continuous integration (CI)](https://github.com/spinalcordtoolbox/spinalcordtoolbox/actions) to automatically run tests, and to perform code analysis (linting, coverage, etc.) on new contributions.

For pull requests, only key platforms (macOS, Ubuntu, Windows) are tested in most cases. However, daily tests for additional platforms (Arch, Debian, WSL) are run automatically on the master branch as well.

SCT uses GitHub Actions. GH Actions uses 'workflows' to define what should be run. Our workflow files are stored in the [`.github/workflows`](https://github.com/spinalcordtoolbox/spinalcordtoolbox/tree/master/.github/workflows) directory.

> Note: SCT previously used Travis.org for CI testing. After Travis [changed its pricing model](https://www.jeffgeerling.com/blog/2020/travis-cis-new-pricing-plan-threw-wrench-my-open-source-works), we made the switch to GitHub Actions. 

-----

### Automated workflows

The majority of our GitHub actions are triggered automatically, either periodically ([`schedule`](https://docs.github.com/en/actions/writing-workflows/choosing-when-your-workflow-runs/events-that-trigger-workflows#schedule)) or on a new commit push ([`push`](https://docs.github.com/en/actions/writing-workflows/choosing-when-your-workflow-runs/events-that-trigger-workflows#push)). Naturally, these will be run without your input, with most sending you an email if they fail to run. 

> Note: A GitHub CI action failing is not always the result of changes you made! For example, the task which checks for broken links ([`Check for broken links`](https://github.com/spinalcordtoolbox/spinalcordtoolbox/actions/workflows/check-broken-links.yml)) can fail if the server a URL references is down. If in doubt, you can select the failed GitHub action to view a log of its output; review it and see what went wrong, and go from there.

### Manually-executed workflows

Many GitHub Actions can also be triggered upon request via "[`workflow_dispatch`](https://docs.github.com/en/actions/managing-workflow-runs/manually-running-a-workflow)". One of these is the `Tests` workflow; this allows to to request GitHub to re-run all tests on a given branch without needing to make a new commit to the repo. 

To run a task with this capability, navigate to the [Actions](https://github.com/spinalcordtoolbox/spinalcordtoolbox/actions/) page of this repository. You can then select the workflow you want from the sidebar to the left, and (assuming it has a `workflow_dispatch` trigger) an option to manually trigger it should appear: 

![Screenshot from 2021-06-01 09-49-20](https://user-images.githubusercontent.com/16181459/120334561-ba4b3d80-c2be-11eb-991d-50d93c97a8e1.png)

-----

### CI-related issues

SCT uses a [`CI` label](https://github.com/spinalcordtoolbox/spinalcordtoolbox/labels/CI) to keep track of issues and quirks with GitHub Actions.

