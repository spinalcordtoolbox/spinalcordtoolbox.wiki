### Pull requests

SCT uses Sphinx to build its documentation, and ReadTheDocs to host the documentation. (You can find more information about hosting on the [**spinalcordtoolbox.com**](https://github.com/spinalcordtoolbox/spinalcordtoolbox/wiki/Websites%3A-spinalcordtoolbox.com) Wiki page.)

When you create a pull request, the documentation will be automatically built and displayed in GitHub's PR UI every time you push to that branch:

![](https://user-images.githubusercontent.com/2482071/104243082-0855c680-542e-11eb-9169-0c2c7d5dec9f.png)

In our Sphinx config, `sphinx.fail_on_warning` is set, so you won't be able to merge your PR if warnings or errors are added due to documentation changes.

### Local builds

You can also locally build the docs. To do this, you will need to install a few additional dependencies:

```bash
cd $SCT_DIR
source python/etc/profile.d/conda.sh
conda activate venv_sct
pip install -e ".[docs]"
```

This will install the necessary dependencies required to build the documentation. Then, you can move to the documentation directory and run build commands.

```bash
cd documentation
# `make clean` removes previous builds, `make html` builds the docs, so combine for ease
make clean html
# After the first `make clean html`, you can just run `make html` to save time. :)
```