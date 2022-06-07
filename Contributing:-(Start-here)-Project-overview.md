This document describes the high-level architecture of SCT. If you're looking to familiarize yourself with SCT's codebase, you're in the right place!

## Bird's eye view

On the highest level, `spinalcordtoolbox` is a set of command-line tools used to process spinal cord [MRI imaging data](https://nipy.org/nibabel/tutorials.html#tutorials). Some of SCT's main uses include:

* **Spinal cord segmentation:** A spinal cord MRI image will typically contain other visual features, such as vertebral discs and tissue, so it is useful to identify the cord within the image.
* **Template registration:** This is a method for aligning scans from different subjects using a common reference space called a 'template'.
* **Motion correction:** Subjects may move during MRI scans, so it is helpful to correct motion artifacts and to adjust any shifts between time-axis slices of the image.
* **Metric calculation:** This includes cross-sectional area (CSA), symmetry, orientation, diameter, and other shape-based metrics of the spinal cord.
* And many more...

SCT's user base consists primarily of [researchers, physicians, RF technicians, and radiologists](https://spinalcordtoolbox.com/en/latest/overview/testimonials.html). As such, SCT's primary application is in [medical imaging studies](https://spinalcordtoolbox.com/en/latest/overview/studies.html).

## Codemap

The sections below highlight important areas of the code base. These are the areas that a recurring contributor would focus on most.

> **Note:** `./` is used here to denote the root of this repository.

### → `./spinalcordtoolbox/scripts/`

This directory contains SCT's command-line scripts. This is the most important part of the project, and is how our users interact with SCT.

These scripts mainly contain argument parsing and file I/O logic, so you can think of them as entry points into the `spinalcordtoolbox` Python package. However, most of the actual image processing is separated out into other modules within `spinalcordtoolbox`.

### → `./spinalcordtoolbox/`

Besides the `scripts/` directory, the `spinalcordtoolbox` package contains several other modules that act as an API backend for the command-line entry points. The goal is to separate the "CLI layer" from the "API layer", with the CLI layer being built on top of the functions ffrom the API layer, as illustrated in the figure below.

<p align="center">
  <img src="https://github.com/spinalcordtoolbox/doc-figures/raw/master/internal-dev-docs/cli-vs-api.png">
</p>

The goal of separating out core functionality like this is to allow developers to build their own scripts on top the modules within `spinalcordtoolbox`. For more information about the separation of layers, refer to the [API code vs. CLI code](https://github.com/neuropoly/spinalcordtoolbox/wiki/Programming%3A-API-code-vs-CLI-code) page.

### → `./setup.py` and `./install_sct`

Like many Python packages, SCT uses `setuptools` for building the package. However, `setup.py` can't currently be used to fully install the package and its dependencies for the reasons outlined in [Issue #1526: Packaging](https://github.com/neuropoly/spinalcordtoolbox/issues/1526) and [Issue #2669: Packaging Dependencies](https://github.com/neuropoly/spinalcordtoolbox/issues/2669). 

Because `setup.py` is not enough, we rely on a separate shell script (`install_sct`) to take care of the following extra steps:

* Downloading large non-pip dependencies, e.g. deep learning model files.
* Selecting which versions of pip dependencies to install (choosing between [flexible, open requirements](https://packaging.python.org/en/latest/discussions/install-requires-vs-requirements/#install-requires) for development, or [frozen requirements](https://packaging.python.org/en/latest/discussions/install-requires-vs-requirements/#requirements-files) for reproducible stable releases).
* Editing the user's shell RC file to make the command-line scripts available in the terminal.
* Running a post-install test that verifies the installation.

### → `./bin/`

After installation, this directory is where CLI script entry points and pre-compiled binary dependencies are placed. `install_sct` will edit the user's `$PATH` to include this directory so that the command-line tools can be called.

### → `./documentation/`

This directory contains documentation pages written for [Sphinx](https://www.sphinx-doc.org/en/master/) and [ReadTheDocs](https://readthedocs.org/). For more information, refer to the [Documentation](https://github.com/neuropoly/spinalcordtoolbox/wiki/Documentation) Wiki section.

### → `./testing/`

This directory is where new Pytest tests are written. For more information about the types of tests, how to run tests, and how to write tests, refer to the [Testing](https://github.com/neuropoly/spinalcordtoolbox/wiki/Testing) Wiki page.

### → `./.github/workflows/`

This directory contains the workflow files that define our GitHub Actions CI builds, including tests and linting style checks.

### → `./setup.cfg` and `./.readthedocs.yml`

These are a configuration files for various third-party services that SCT developers rely on:

- `setup.cfg`: Contains project-wide options for several different Python development packages, including `pytest`, `flake8`, and `coverage`.
- `.readthedocs.yml`: Contains configuration options specific to ReadTheDocs, the hosting service SCT uses for its documentation.

### → `./dev/`

This is the location for scripts that are used in development, but are not part of the core `spinalcordtoolbox` package. Some examples: 

* Utility scripts to automate menial tasks
* Scripts used to train machine learning models
* Scripts used to generate templates/atlases
* Scripts used to build pre-compiled binaries used by SCT.

It is especially important to preserve the training and testing code for machine learning models, because many of the contributions to SCT are made by research students with methods published as part of conference papers or workshops. Storing source code in a static, open location helps provide transparency for the underlying methodologies.

## Next steps

If you've read this page and are interested in contributing to SCT, please try [installing SCT for development](https://github.com/spinalcordtoolbox/spinalcordtoolbox/wiki/Contributing%3A-Installing-SCT-for-development) next.

----

> Thanks to [**ARCHITECTURE.md**](https://matklad.github.io//2021/02/06/ARCHITECTURE.md.html) and [**JIRA is an antipattern**](https://techcrunch.com/2018/12/09/jira-is-an-antipattern/?) (specifically the section on prose) for inspiring this page.