## Installing for development

First, check out the project using one of the methods below:

If you're a project member, you should have ssh/https access to github.com/neuropoly:
```sh
git clone git@github.com:neuropoly/spinalcordtoolbox.git
```

Else, feel free to fork the project on github and checkout your fork:
```sh
git clone git@github.com:zougloub/spinalcordtoolbox.git
```

Then, run the installer using the following commands:

~~~
cd spinalcordtoolbox
./install_sct
~~~

This will install SCT to a fresh conda environment using `pip install -e .`. It will also download some additional large dependencies, such as datasets, deep learning models, and template files.

## Using SCT's conda environment

To activate SCT's python, the following should be done:

~~~
source ${SCT_DIR}/python/etc/profile.d/conda.sh
conda activate venv_sct
~~~

Alternatively, if you are using PyCharm, you can configure your project interpreter to be this conda environment, too.

1. File > Settings > Project: spinalcordtoolbox > **Python interpreter**
2. Gear in top-right > **Show all**
3. `+` in top-right > **"Conda environment"** in top-left
4. Check "Existing environment", then set **Interpreter:** to `/home/user/spinalcordtoolbox/python/envs/venv_sct/bin/python`. (Replace "`/home/user/spinalcordtoolbox/`" with the SCT installation directory you're using for development.)

If done correctly, you should be able to run/debug scripts using the same installation as the SCT scripts in your path. 

Comparable steps should be available for the IDE of your choice.

## Reinstalling after changes to packages, CLI, etc.

The changes below require the SCT installation to be refreshed.

### New CLI command

If a new CLI command is added, you will need to re-run the entire `install_sct` script. This is because `install_sct` contains steps to expose the CLI entry points created inside SCT's `venv_sct` virtual environment. 

```bash
## Create launchers for Python scripts
print info "Creating launchers for Python scripts..."
mkdir -p "$SCT_DIR/$BIN_DIR"
for file in "$SCT_DIR"/python/envs/venv_sct/bin/*sct*; do
  cp "$file" "$SCT_DIR/$BIN_DIR/" || die "Problem creating launchers!"
done.
```

`pip install -e .` by itself will only make the new CLI command available in the virtual environment.

### Upgraded dependency

Re-running `install_sct` isn't necessary if an upstream `pip` dependency has been upgraded and you want to test it locally (e.g. `ivadomed`). Instead, you can just run:

```bash
# Make sure SCT's conda environment is activated first
pip install --upgrade PackageName
```
