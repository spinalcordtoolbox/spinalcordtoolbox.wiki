## Building the documentation

SCT uses Sphinx to build its documentation, and ReadTheDocs to host the documentation. When you create a pull request, the documentation will be automatically built and displayed in GitHub's PR UI every time you push to that branch:

![](https://user-images.githubusercontent.com/2482071/104243082-0855c680-542e-11eb-9169-0c2c7d5dec9f.png)

In our Sphinx config, `sphinx.fail_on_warning` is set, so you won't be able to merge your PR if warnings or errors are added due to documentation changes.

You can also locally build the docs. To do this, you will need to install a few additional dependencies:

```
pip install sphinx sphinx_rtd_theme sphinxcontrib.programoutput recommonmark
```

Then, you can move to the documentation directory and run build commands.

```bash
cd documentation
# `make clean` removes previous builds, `make html` builds the docs, so combine for ease
make clean html
```

## Documentation for SCT's CLI scripts

SCT provides step-by-step usage examples for its CLI scripts. These can be found in the [Tutorials](https://spinalcordtoolbox.com/en/stable/user_section/tutorials.html) section of the rendered documentation. Be sure to update these tutorials alongside any breaking changes to the functionality of scripts.

SCT also uses `argparse` to document its scripts. Calling `<sct_script> -h` will bring up the help description for that script. These help descriptions are also displayed verbatim on the [Command-line Tools](https://spinalcordtoolbox.com/en/stable/user_section/command-line.html) page of the documentation. This is done using the `sphinxcontrib.programoutput` package. 

Updating the text of help descriptions should be fairly straightforward. However, if you are adding new arguments or changing argparse functionality, you should refer to the [Argparse conventions](https://github.com/neuropoly/spinalcordtoolbox/wiki/Programming:-CLI-script-conventions-(structure,-argparse)#argparse-conventions) Wiki section for programming conventions.

## Documentation for SCT's Python API

SCT automatically generates API function descriptions using docstrings and Sphinx's `automodule` functionality, which is rendered on the [Python API](https://spinalcordtoolbox.com/en/stable/dev_section/api.html) page of the documentation.

As SCT's Python API is not stable (or even accessible to users), filling in these docstrings has not been a high priority. 

> **TODO:** Write guidelines for docstring best practices. 