# Installing for development

Table of Contents:

1. [Cloning SCT](#step-1-cloning-the-sct-repository)
2. [Installing SCT](#step-2-installing-sct)
3. [Activating SCT's virtual environment](#step-3-accessing-scts-virtual-environment-inside-your-development-environment)
4. [Installing FSLeyes (Linux/macOS only)](#step-4-installing-fsleyes-linuxmacos-only)
5. [Linting on every commit](#step-5-linting-automatically)
6. [Next steps](#next-steps)

## Step 1: Cloning the SCT repository

If you are a first time contributor, we recommend that you first [fork the SCT repo](https://docs.github.com/en/get-started/quickstart/fork-a-repo) to your GitHub account by clicking the **Fork** button in the top-right corner of the page:

![fork-button](https://upload.wikimedia.org/wikipedia/commons/2/26/Fork_button.jpg)

Next, make sure you have `git` installed. Once you do, you can checkout your fork into your local environment using the following command:

```bash
git clone git@github.com:{YOUR_USERNAME}/spinalcordtoolbox.git
```

If instead you are a recurring member of the SCT developer team, you should have write access to the SCT repository. If so, we recommend working directly from the main `spinalcordtoolbox` repository instead:

```bash
git clone git@github.com:spinalcordtoolbox/spinalcordtoolbox.git
```

## Step 2: Installing SCT

Then, run the installer using the following commands:

#### Linux/macOS

~~~bash
cd spinalcordtoolbox
./install_sct
~~~

#### Windows

```bash
# First, you will need to make sure you have `Python 3.8` installed and added to the PATH
# Then, run:
cd spinalcordtoolbox
install_sct.bat
# Then follow the instructions to add SCT to the PATH
```

This will install SCT to a fresh virtual environment using `pip install -e .`. It will also download some additional large dependencies, such as datasets, deep learning models, and template files.

### Step 2b: Reinstalling SCT after changes to packages, CLI, etc.

If at any point, you need to refresh your installation of SCT (to update some part of the installation), you have a few options:

<details> 

* **If you've changed git branches:** Thankfully, the command `./install_sct` will install the `spinalcordtoolbox` package in [Editable Mode](https://stackoverflow.com/a/35064498). So, if you change branches using `git checkout`, then those changes will be automatically reflected in SCT's command-line interface (no reinstall necessary).
* **If a new CLI command is added:** In this case, you will need to re-run the entire `install_sct` script. This is because `install_sct` contains steps to expose the CLI entry points created inside SCT's `venv_sct` virtual environment. 
* **If a dependency has been updated**: In this case, you can simply activate the virtual environment:

   Linux/macOS:

   ```bash
   source $SCT_DIR/python/bin/activate venv_sct
   ```

   Windows:

   ```bash
   cd spinalcordtoolbox
   venv_sct\Scripts\activate.bat
   ```

   Then run:

   ```bash
   pip install --upgrade {PACKAGE_NAME}
   ```

</details>

## Step 3: Accessing SCT's virtual environment inside your development environment

To activate SCT's virtual environment, you can run the following commands:

#### Linux/macOS

```bash
source $SCT_DIR/python/bin/activate venv_sct
```

#### Windows

```bash
cd spinalcordtoolbox
venv_sct\Scripts\activate.bat
```

You should now have access to the packages installed inside SCT's virtual environment, and should be able to run commands such as these:

```console
(venv_sct) joshua@tadpole:~$ which python
/home/joshua/repos/spinalcordtoolbox/python/envs/venv_sct/bin/python
(venv_sct) joshua@tadpole:~$ python --version
Python 3.7.11
(venv_sct) joshua@tadpole:~$ pytest "${SCT_DIR}/testing/cli/test_cli_sct_deepseg_sc.py"
Status: 100%|██████████████████████████████| 7.17M/7.17M [00:01<00:00, 5.48MB/s]
Done!

============================= test session starts ==============================
platform linux -- Python 3.7.11, pytest-6.2.5, py-1.11.0, pluggy-1.0.0 -- /home/joshua/repos/spinalcordtoolbox/python/envs/venv_sct/bin/python
cachedir: .pytest_cache
rootdir: /home/joshua/repos/spinalcordtoolbox, configfile: setup.cfg
plugins: console-scripts-1.2.1, ordering-0.6, cov-3.0.0, forked-1.3.0, xdist-2.1.0
collected 2 items                                                              

repos/spinalcordtoolbox/testing/cli/test_cli_sct_deepseg_sc.py::test_sct_deepseg_sc_check_output_exists PASSED [ 50%]
repos/spinalcordtoolbox/testing/cli/test_cli_sct_deepseg_sc.py::test_sct_deepseg_sc_qc_report_exists PASSED [100%]

======================== 2 passed, 40 warnings in 7.77s ========================
```

### Alternative for PyCharm users

If you are using [PyCharm](https://www.jetbrains.com/pycharm/), you can configure your [project's Python interpreter](https://www.jetbrains.com/help/pycharm/configuring-python-interpreter.html) to be the Python from SCT's virtual environment. (Comparable steps should be available for the IDE of your choice.)

#### Linux/macOS

1. File > Settings > Project: spinalcordtoolbox > **Python interpreter**
2. Gear in top-right > **Show all**
3. `+` in top-right > **"Conda environment"** in top-left
4. Check "Existing environment", then set **Interpreter:** to `${SCT_DIR}/python/envs/venv_sct/bin/python`. (NB: Replace ${SCT_DIR} with the location of the SCT installation directory.)

#### Windows

1. File > Settings > Project: spinalcordtoolbox > **Python interpreter**
2. Gear in top-right > **Show all**
3. `+` in top-right > **"Virtualenv Environment"** in top-left
4. Check "Existing environment", then set **Interpreter:** to `${SCT_DIR}/venv_sct`. (NB: Replace ${SCT_DIR} with the location of the SCT installation directory.)

If done correctly, you should now be able create run/debug configurations for SCT's CLI scripts using your development installation of SCT.

## Step 4: Installing FSLeyes (Linux/macOS only)

While not strictly necessary, FSLeyes is a very useful tool for viewing and analyzing MRI data. Regular contributors to SCT often work with [NIfTI images](https://radiopaedia.org/articles/nifti-file-format), but typical image viewers cannot open this kind of image, so FSLeyes helps quite a lot for inspecting and understanding these images.

The easiest way to install FSLeyes is via [`conda`](https://jakevdp.github.io/blog/2016/08/25/conda-myths-and-misconceptions/). And, the quickest way to create a fresh conda environment is to use the copy of Miniconda that ships with SCT:

```bash
source ${SCT_DIR}/python/etc/profile.d/conda.sh
conda create -c conda-forge -p ~/fsleyes_env fsleyes -y
```

Likewise, updating fsleyes can be done in a very similar way:

```
source ${SCT_DIR}/python/etc/profile.d/conda.sh
conda activate fsleyes_env 
conda update fsleyes -c conda-forge
```

Then, to make life even easier, we can add a symbolic link to the `fsleyes` command from inside the `/usr/local/bin/` directory. This will allow you to run `fsleyes` directly from your terminal, without having to activate the FSLeyes conda environment.

```bash
sudo ln -s ~/fsleyes_env/bin/fsleyes /usr/local/bin/fsleyes
```

Of course, if you're familiar with Anaconda/Miniconda, and know how to create and activate conda environments yourself, then feel free to use a different method if you prefer.

## Step 5: Linting automatically

This step is entirely optional, but may save you some annoyance if/when you submit a pull request.
The SCT repository is configured to [automatically run Python linting](https://github.com/spinalcordtoolbox/spinalcordtoolbox/blob/master/.github/workflows/lint_code.yml) on the code from every pull request, to check the source code formatting, and will prevent merging code which isn't formatted correctly.

You can avoid failed linting checks by adding a Git pre-commit hook which will automatically run Python linting on your computer before uploading your code to the SCT repository. To do this:

1. First activate SCT's virtual environment and install `flake8` using `pip install flake8`.
2. Then, put the following code in a file called `.git/hooks/pre-commit` (with no file extension) and make it executable (that is, run `chmod +x .git/hooks/pre-commit` inside the repository):

```bash
#!/bin/bash
set -eu -o pipefail
trap 'echo "Failed pre-commit hook"' ERR
source "$SCT_DIR"/python/bin/activate venv_sct
git diff --name-only --diff-filter=d --cached |\
    (grep '\.py$' || (($? < 2)) ) |\
    xargs --delimiter='\n' --no-run-if-empty flake8
```

3. If you are using an IDE's commit interface such as PyCharm, you may need to also configure your commit settings (e.g. by using the gear button to set the "After commit -> Run tool" setting).

Additionally, if at some point you want to make a Git commit while bypassing the linting check, you can run `git commit --no-verify`.

## Next steps

If you've installed SCT and are looking for what to do next, we recommend checking out the following pages:

1. ["good first issues"](https://github.com/spinalcordtoolbox/spinalcordtoolbox/labels/good%20first%20issue): These are small tasks that will help you get familiar with SCT's typical workflow (opening a branch, submitting a pull request, receiving a PR review, and responding to feedback). P
2. [NeuroPoly Contributing Guidelines](https://intranet.neuro.polymtl.ca/geek-tips/contributing): Once you've found an issue to tackle, this page will provide you with some basic guidance on using Git/GitHub, including how to open issues, work on branches, and submit pull requests.
3. [Tutorials](https://spinalcordtoolbox.com/user_section/tutorials.html): After you've submitted your first pull request, we recommend trying out SCT's tutorials. These pages will introduce to some of the most important commands in the SCT package, and give you a feel for how to apply SCT using real-world data.