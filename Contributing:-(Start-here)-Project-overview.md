This document describes the high-level architecture of SCT. If you want to familiarize yourself with the code base, you're in the right place!

> NB: Thanks to the articles [**ARCHITECTURE.md**](https://matklad.github.io//2021/02/06/ARCHITECTURE.md.html) and [**JIRA is an antipattern**](https://techcrunch.com/2018/12/09/jira-is-an-antipattern/?) (specifically the section on prose) for inspiring this page.

## Bird's eye view

On the highest level, `spinalcordtoolbox` is a set of command-line tools used to process spinal cord MRI images. Typical processing tasks include:

* **Spinal cord segmentation:** An MRI image will contain other features, such as vertebral discs and tissue, so it is useful to identify the cord within the image.
* **Template registration:** This is a method for aligning scans from different subjects using a common reference space called a 'template'.
* **Motion correction:** Subjects may move during MRI scans, so it is helpful to correct motion artifacts, and to adjust any shifts within the image.
* **Metric calculation:** Typical metrics include cross-sectional area (CSA) of the spinal cord.

There are many data formats for MRI images, but SCT works primarily with the [NIfTI-1 Data Format](https://nifti.nimh.nih.gov/nifti-1/). (If you are new to working with medical imaging data, the [documentation](https://nipy.org/nibabel/coordinate_systems.html) for the `nibabel` library is a good introduction. SCT uses `nibabel` extensively in its backend, so it is helpful to learn about its data format.)

SCT's user base consists primarily of researchers, physicians, RF technicians, and radiologists. As such, SCT's primary application is in [medical imaging studies](https://spinalcordtoolbox.com/en/stable/overview/references.html#applications).

## Codemap

The sections below highlight important areas of the code base. These are the areas that a recurring contributor would focus on most.

### `./spinalcordtoolbox/scripts`

### `./spinalcordtoolbox/`

### `./install_sct`

### `./bin/`

### `./documentation/`

### `./unit_testing/`

### `./.github/`

### `./dev/`

