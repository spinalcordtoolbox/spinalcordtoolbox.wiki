# Installing for development

> **Note:** SCT is designed for use on macOS and Linux operating systems. If you are using a Windows machine, you won't be able to install SCT natively. In that case, we recommend that you look into [setting up a Linux virtual machine](https://blog.storagecraft.com/the-dead-simple-guide-to-installing-a-linux-virtual-machine-on-windows/) for development.

## Step 1: Cloning the SCT repository

If you are a first time contributor, we recommend that you first [fork the SCT repo](https://docs.github.com/en/get-started/quickstart/fork-a-repo) to your GitHub account by clicking the **Fork** button in the top-right corner of the page:

![](https://docs.github.com/assets/images/help/repository/fork_button.jpg)

Then, checkout your fork into your local environment using the following command:

```bash
git clone git@github.com:{YOUR_USERNAME}/spinalcordtoolbox.git
```

If instead you are a recurring member of the SCT developer team, you should have write access to the SCT repository. If so, we recommend working directly from the main `spinalcordtoolbox` repository instead:

```bash
git clone git@github.com:spinalcordtoolbox/spinalcordtoolbox.git
```

## Step 2: Installing SCT

Then, run the installer using the following commands:

~~~
cd spinalcordtoolbox
./install_sct
~~~

This will install SCT to a fresh conda environment using `pip install -e .`. It will also download some additional large dependencies, such as datasets, deep learning models, and template files.

### Step 2b: Reinstalling SCT after changes to packages, CLI, etc.

If at any point, you need to refresh your installation of SCT (to update some part of the installation), you have a few options:

<details> 

* **If you've changed git branches:** Thankfully, the command `./install_sct` will install the `spinalcordtoolbox` package in [Editable Mode](https://stackoverflow.com/a/35064498). So, if you change branches using `git checkout`, then those changes will be automatically reflected in SCT's command-line interface (no reinstall necessary).
* **If a new CLI command is added:** In this case, you will need to re-run the entire `install_sct` script. This is because `install_sct` contains steps to expose the CLI entry points created inside SCT's `venv_sct` virtual environment. 
* **If a dependency has been updated**: In this case, you can simply activate the conda environment:

   ```bash
   source ${SCT_DIR}/python/etc/profile.d/conda.sh
   conda activate venv_sct
   ```

   Then run:

   ```bash
   pip install --upgrade {PACKAGE_NAME}
   ```

</details>

## Step 3: Accessing SCT's conda environment inside your development environment

To activate SCT's conda environment, you can run the following commands:

~~~bash
source ${SCT_DIR}/python/etc/profile.d/conda.sh
conda activate venv_sct
~~~

Alternatively, if you are using [PyCharm](https://www.jetbrains.com/pycharm/), you can configure your [project's Python interpreter](https://www.jetbrains.com/help/pycharm/configuring-python-interpreter.html) to be the Python from SCT's conda environment. (Comparable steps should be available for the IDE of your choice.)

1. File > Settings > Project: spinalcordtoolbox > **Python interpreter**
2. Gear in top-right > **Show all**
3. `+` in top-right > **"Conda environment"** in top-left
4. Check "Existing environment", then set **Interpreter:** to `/home/user/spinalcordtoolbox/python/envs/venv_sct/bin/python`. (Replace "`/home/user/spinalcordtoolbox/`" with the SCT installation directory you're using for development.)

If done correctly, you should now be able create run/debug configurations for SCT's CLI scripts using your development installation of SCT.

## Step 4: Installing FSLeyes 

While not strictly necessary, FSLeyes is a very useful tool for viewing and analyzing MRI data. Regular contributors to SCT often work with [NIfTI images](https://radiopaedia.org/articles/nifti-file-format), but typical image viewers cannot open this kind of image, so FSLeyes helps quite a lot for inspecting and understanding these images.

The easiest way to install FSLeyes is via [`conda`](https://jakevdp.github.io/blog/2016/08/25/conda-myths-and-misconceptions/). And, the quickest way to create a fresh conda environment is to use the copy of Miniconda that ships with SCT:

```bash
source ${SCT_DIR}/python/etc/profile.d/conda.sh
conda create -c conda-forge -p ~/fsleyes_env fsleyes -y
```

Then, to make life even easier, we can add a symbolic link to the `fsleyes` command from inside the `/usr/local/bin/` directory. This will allow you to run `fsleyes` directly from your terminal, without having to activate the FSLeyes conda environment.

```bash
sudo ln -s ~/fsleyes_env/bin/fsleyes /usr/local/bin/fsleyes
```

Of course, if you're familiar with Anaconda/Miniconda, and know how to create and activate conda environments yourself, then feel free to use a different method if you prefer.

## Next steps

If you've installed SCT and are looking for what to do next, we recommend:

* Picking one of SCT's [**"good first issues"**](https://github.com/spinalcordtoolbox/spinalcordtoolbox/labels/good%20first%20issue) to complete. These are small tasks that will help you get familiar with SCT's typical workflow (opening a branch, submitting a pull request, receiving a PR review, and responding to feedback).
* Once you've found an issue to tackle, take a look at the [NeuroPoly Contributing Guidelines](https://intranet.neuro.polymtl.ca/software-development/contributing). This page provides some basic guidance on using Git/GitHub, including how to open issues, work on branches, and submit pull requests.
* Finally, if you're interested in becoming a recurring contributor, we recommend trying out SCT's [**tutorials**](https://spinalcordtoolbox.com/user_section/tutorials.html). These pages will introduce to some of the most important commands in the SCT package, and give you a feel for how to apply SCT using real-world data.