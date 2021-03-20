This document describes the high-level architecture of SCT. If you want to familiarize yourself with the code base, you're in the right place!

> Thanks to [**ARCHITECTURE.md**](https://matklad.github.io//2021/02/06/ARCHITECTURE.md.html) and [**JIRA is an antipattern**](https://techcrunch.com/2018/12/09/jira-is-an-antipattern/?) (specifically the section on prose) for inspiring this page.

## Bird's eye view

On the highest level, `spinalcordtoolbox` is a set of command-line tools used to process spinal cord MRI images. Some examples of what SCT is used for include:

* **Spinal cord segmentation:** A spinal cord MRI image will typically contain other features, such as vertebral discs and tissue, so it is useful to identify the cord within the image.
* **Template registration:** This is a method for aligning scans from different subjects using a common reference space called a 'template'.
* **Motion correction:** Subjects may move during MRI scans, so it is helpful to correct motion artifacts, and to adjust any shifts within the image.
* **Metric calculation:** Typical metrics include cross-sectional area (CSA) of the spinal cord.

There are many data formats for MRI images, but SCT works primarily with the [NIfTI-1 Data Format](https://nifti.nimh.nih.gov/nifti-1/). (If you are new to working with medical imaging data, the [documentation](https://nipy.org/nibabel/coordinate_systems.html) for the `nibabel` library is a good introduction. SCT uses `nibabel` extensively in its backend, so it is helpful to learn about its data format.)

SCT's user base consists primarily of researchers, physicians, RF technicians, and radiologists. As such, SCT's primary application is in [medical imaging studies](https://spinalcordtoolbox.com/en/stable/overview/references.html#applications).

## Codemap

The sections below highlight important areas of the code base. These are the areas that a recurring contributor would focus on most.

### `./spinalcordtoolbox/scripts`

Within the `spinalcordtoolbox` package is the `scripts/` directory, which contains entry points for the command-line tools. The entry points contain logic for argument parsing and file I/O, but most of the image processing is done in separate modules.

### `./spinalcordtoolbox/`

Besides `scripts/`, this directory contains several other modules that act as a API backend for command-line entry points. The idea here is for there to be a separation between layers, as illustrated in the figure below.

<p align="center">
  <img src="https://github.com/spinalcordtoolbox/doc-figures/raw/master/internal-dev-docs/cli-vs-api.png">
</p>

The goal of separating out core functionality like this is to allow developers to build other tools on top `spinalcordtoolbox` when it is able to be published on PyPI. For more information about the separation of layers, refer to [API code vs. CLI code](https://github.com/neuropoly/spinalcordtoolbox/wiki/Programming%3A-API-code-vs-CLI-code)

### `./setup.py`

Like many Python packages, SCT uses `setuptools` for building the package. However, `setup.py`, can't currently be used to `pip` install the package for the reasons outlined in [Issue #1526: Packaging](https://github.com/neuropoly/spinalcordtoolbox/issues/1526) and [Issue #2669: Packaging Dependencies](https://github.com/neuropoly/spinalcordtoolbox/issues/2669)

Instead, we rely on a separate shell script to install SCT.

### `./install_sct`

This script is adds a number of additional setups before and after `setup.py`, namely:

* Handling `pytorch-cpu`, which is not available via PyPI.
* Downloading large dependencies, e.g. deep learning model files.
* Editing the user's shell RC file to make the command-line scripts available.
* Running a post-install test that verifies the installation.

### `./bin/`

After installation, this directory is where entry points and pre-compiled binary dependencies are placed. `install_sct` will edit the user's `$PATH` to include this directory.

### `./documentation/`

### `./unit_testing/`

### `./.github/`

### `./dev/`

