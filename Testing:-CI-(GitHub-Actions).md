## Overview

SCT currently uses [continuous integration (CI)](https://github.com/spinalcordtoolbox/spinalcordtoolbox/actions) to automatically run tests, and to perform code analysis (linting, coverage, etc.) on new contributions.

For pull requests, only key platforms (macOS, Ubuntu, CentOS) are tested. However, we also test additional platforms (Arch, Debian, WSL) daily using a schedule trigger.

SCT uses GitHub Actions. GH Actions uses 'workflows' to define what should be run. Our workflow files are stored in the [`.github/workflows`](https://github.com/spinalcordtoolbox/spinalcordtoolbox/tree/master/.github/workflows) directory.

> Note: SCT previously used Travis.org for CI testing. After Travis [changed its pricing model](https://www.jeffgeerling.com/blog/2020/travis-cis-new-pricing-plan-threw-wrench-my-open-source-works), we made the switch to GitHub Actions. 

-----

### Manually running workflows

If you would like to run tests for a branch without making a pull request, you can navigate to the [Actions](https://github.com/spinalcordtoolbox/spinalcordtoolbox/actions/) page. Some of the workflows (for example, [`tests.yml`](https://github.com/spinalcordtoolbox/spinalcordtoolbox/actions/workflows/tests.yml)) will have a "[`workflow_dispatch`](https://docs.github.com/en/actions/managing-workflow-runs/manually-running-a-workflow)" dialog that lets you run the tests manually:

![Screenshot from 2021-06-01 09-49-20](https://user-images.githubusercontent.com/16181459/120334561-ba4b3d80-c2be-11eb-991d-50d93c97a8e1.png)

-----

### CI-related issues

SCT uses a [`CI` label](https://github.com/spinalcordtoolbox/spinalcordtoolbox/labels/CI) to keep track of issues and quirks with GitHub Actions.

