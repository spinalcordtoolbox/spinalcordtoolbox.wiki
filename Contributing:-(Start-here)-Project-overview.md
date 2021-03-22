This document describes the high-level architecture of SCT. If you want to familiarize yourself with the code base, you're in the right place!

> Thanks to [**ARCHITECTURE.md**](https://matklad.github.io//2021/02/06/ARCHITECTURE.md.html) and [**JIRA is an antipattern**](https://techcrunch.com/2018/12/09/jira-is-an-antipattern/?) (specifically the section on prose) for inspiring this page.

## Bird's eye view

On the highest level, `spinalcordtoolbox` is a set of command-line tools used to process spinal cord MRI images. SCT's main uses include:

* **Spinal cord segmentation:** A spinal cord MRI image will typically contain other features, such as vertebral discs and tissue, so it is useful to identify the cord within the image.
* **Template registration:** This is a method for aligning scans from different subjects using a common reference space called a 'template'.
* **Motion correction:** Subjects may move during MRI scans, so it is helpful to correct motion artifacts, and to adjust any shifts within the image.
* **Metric calculation:** Typical metrics include cross-sectional area (CSA) of the spinal cord.

There are many data formats for MRI images, but SCT works primarily with the [NIfTI-1 Data Format](https://nifti.nimh.nih.gov/nifti-1/). (If you are new to working with medical imaging data, the [documentation](https://nipy.org/nibabel/coordinate_systems.html) for the `nibabel` library is a good introduction. SCT uses `nibabel` extensively in its backend, so it is helpful to learn about its data format.)

SCT's user base consists primarily of researchers, physicians, RF technicians, and radiologists. As such, SCT's primary application is in [medical imaging studies](https://spinalcordtoolbox.com/en/stable/overview/references.html#applications).

## Codemap

The sections below highlight important areas of the code base. These are the areas that a recurring contributor would focus on most.

### `/spinalcordtoolbox/scripts`

Within the `spinalcordtoolbox` package is the `scripts/` submodule, which contains entry points for the command-line tools. The entry points contain logic for argument parsing and file I/O, but most of the image processing is separated out into other modules.

### `./spinalcordtoolbox/`

Besides `scripts/`, the package contains several other modules that act as a API backend for the command-line entry points. The idea here is for there to be a separation between layers, with the CLI layer being built on top of the functions in the API layer, as illustrated in the figure below.

<p align="center">
  <img src="https://github.com/spinalcordtoolbox/doc-figures/raw/master/internal-dev-docs/cli-vs-api.png">
</p>

The goal of separating out core functionality like this is to allow developers to build their own scripts on top the modules within `spinalcordtoolbox`. For more information about the separation of layers, refer to the [API code vs. CLI code](https://github.com/neuropoly/spinalcordtoolbox/wiki/Programming%3A-API-code-vs-CLI-code) page.

### `/setup.py`

Like many Python packages, SCT uses `setuptools` for building the package. However, `setup.py` can't currently be used to fully install the package and its dependencies for the reasons outlined in [Issue #1526: Packaging](https://github.com/neuropoly/spinalcordtoolbox/issues/1526) and [Issue #2669: Packaging Dependencies](https://github.com/neuropoly/spinalcordtoolbox/issues/2669). 

### `/install_sct`

Because `setup.py` is not enough, we rely on a separate shell script (`install_sct`) to take care of the following extra steps:

* Handling `pytorch-cpu`, which is not available via PyPI.
* Downloading large dependencies, e.g. deep learning model files.
* Editing the user's shell RC file to make the command-line scripts available.
* Running a post-install test that verifies the installation.

### `/bin/`

After installation, this directory is where entry points and pre-compiled binary dependencies are placed. `install_sct` will edit the user's `$PATH` to include this directory so that the command-line tools can be called.

### `/install/`

This is a separate directory containing setup scripts for packaging and releasing SCT. For example, SCT relies on pre-compiled binary dependencies, and this directory has scripts to help compile those files.

### `/documentation/`

This directory contains documentation pages written for the Sphinx library. For more information, refer to the [Documentation](https://github.com/neuropoly/spinalcordtoolbox/wiki/Programming%3A-Documentation) Wiki page.

### `/unit_testing/`

This directory is where new Pytest tests are written. For more information, refer to the [Tests](https://github.com/neuropoly/spinalcordtoolbox/wiki/Programming%3A-Tests) Wiki page.

(Note: You may notice that there are other testing directories, such as `/tests/`, `/testing/`, and `/spinalcordtoolbox/testing/`. These directories are left over from previous testing setups, and will be cleaned up as part of [Issue #3219](https://github.com/neuropoly/spinalcordtoolbox/issues/3219).)

### `./.github/workflows/`

This directory contains the workflow files that define our GitHub Actions CI builds, including tests and linting style checks.

### `./dev/`

This is currently a holding area for intermediate code (e.g. for research and development). Here, you will find scripts used in the creation of machine learning models, templates, and atlases, and more. While SCT may only use the end-results of this development, it is important to preserve the training and testing scripts. This is because many of the contributions to SCT are made by research students, and are published as part of conference papers or workshops. So, it helps to have a static location to point back to, in order to provide transparent methodologies.

(Note: There are other directories that are similar in purpose, such as `/util/` and `/flirtsch/`.)