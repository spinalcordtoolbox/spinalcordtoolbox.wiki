# C++ binary dependencies

Currently, SCT depends on 9 total external C++ tools that must be pre-built and packaged:

* 2/9: [SCT binaries](#sct-binaries) (from the `spinalcordtoolbox/dev` folder).
* 2/9: [`ctrDetect` binaries](#ctrDetect-binaries) we borrow from an external contributor to SCT.
* 4/9: [`ANTs` binaries](#ANTs-binaries) we borrow from the external ANTs package.
* 1/9: [`stitching` binary](#stitching-binray) that we borrow from [Team MIRA - BioMedIA](https://github.com/biomedia-mira/stitching).

These binaries are currently built to target 3 different operating systems:

* `binaries_linux`: Linux
* `binaries_osx`: macOS
* `binaries_win`: Windows

The binaries are then [packaged together in a single archive](#packaging-the-9-binaries-together), and distributed alongside SCT using the [`sct_download_data`](https://github.com/spinalcordtoolbox/spinalcordtoolbox/blob/master/spinalcordtoolbox/scripts/sct_download_data.py) function.

----

## SCT binaries

We use 2 binaries that are built from internally-developed C++ source code. The source code for these binaries was originally stored in the `dev` folder, but was moved to a separate [`spinalcordtoolbox-dev`](https://github.com/spinalcordtoolbox/spinalcordtoolbox-dev) repository to minimize clutter/repository file size.

The two binaries are:

* `isct_dice_coefficient`
* `isct_propseg`

The source code for these binaries is not actively developed. (This is because, over the years, SCT evolved into a primarily Python-driven project.)

Because of this, it is rare that these binaries will ever need to be recompiled. (The last time an attempt was made to compile these binaries when SCT began supporting Windows natively.) So, for distribution purposes, we simply host the precompiled binaries on GitHub using [this release](https://github.com/spinalcordtoolbox/spinalcordtoolbox-binaries/releases/tag/binaries_dev).

## `ctrDetect` binaries

We use 2 binaries that were pre-compiled by a collaborator (M. Sdika):

* `spine_detect`
* `spine_train_svm`

Like the `isct_` binaries, these tools are not actively developed. Additionally, the source code is not open (though there is active discussion about this in [Issue #3438](https://github.com/spinalcordtoolbox/spinalcordtoolbox/issues/3438)). Since we can't recompile these ourselves, we simply fetch them from the website they're hosted on: https://www.creatis.insa-lyon.fr/site7/en/ctrDetect

## `ANTs` binaries

ANTs is a collection of dozens of C++ tools for medical image processing. Of these dozens of tools, SCT uses only 4:

* `antsApplyTransforms`
* `antsRegistration`
* `antsSliceRegularizedRegistration`
* `antsComposeMultiTransform`

Unlike the `ctrDetect` and `isct_` binaries, ANTs is open source and actively developed ([`ANTsX/ANTs`](https://github.com/ANTsX/ANTs)), with upstream changes constantly being released year after year. 

Because of this, SCT developers end up recompiling the ANTs binaries much more frequently. So, to aid in the process of recompiling these binaries, the [`build_ANTs`](https://github.com/spinalcordtoolbox/build_ANTs) repository was created. Please refer to the steps in that repository when you would like to update the version of ANTs used in SCT.

## Stitching binary

More recently, the multi-image stitching application [`stitching`](https://github.com/biomedia-mira/stitching) has been incorporated into SCT via the `sct_image -stitch` command. It is written in C++, and like ANTs, requires its own separate build process before it can be integrated into SCT. To aid in the process of recompiling this binary, the [`build_biomedia_stitching`](https://github.com/spinalcordtoolbox/build_biomedia_stitching) repository was created to automate the build procedure.

## Packaging the 9 binaries together

To make distributing the 9 binaries easier, we zip them all up into a single archive (per operating system), which allow them to be installed via the `sct_download_data` command. The packaging procedure has also been automated using the [`spinalcordtoolbox/spinalcordtoolbox-binaries`](https://github.com/spinalcordtoolbox/spinalcordtoolbox-binaries/) repository.

If you need to repackage the binaries, just open a pull request in the `spinalcordtoolbox-binaries` repo to update the links in the `package-binaries.yml` workflow file. Then, submit a second pull request to the `spinalcordtoolbox` repository to update the links in [`sct_download_data`](https://github.com/spinalcordtoolbox/spinalcordtoolbox/blob/master/spinalcordtoolbox/scripts/sct_download_data.py).

----

> Note: This page was rewritten on 2022-05-16 to replace the manual build process with an automated build process. To view the previous contents, click the dropdown below.

<details>

## Overview

SCT depends on pre-compiled binaries which the installer puts under `${SCT_DIR}/bin/`. This page explains where these binaries come from and how they are compiled.

#### isct_ants*

The following binaries come from the [ANTs](http://stnava.github.io/ANTs/) project:

- isct_antsApplyTransforms
- isct_antsRegistration
- isct_antsSliceRegularizedRegistration
- isct_ComposeMultiTransform

They were compiled according following the procedure described below, and then renamed to add the `isct_` suffix.

#### isct_propseg

This binary was compiled using the source code available under `dev/isct_propseg`.

#### isct_dice_coefficient

This binary was compiled using the source code available under `dev/isct_dice_coefficient`.

#### isct_spine_detect, isct_train_svm

These binaries were compiled by a collaborator (M. Sdika) and are available at https://www.creatis.insa-lyon.fr/site7/en/ctrDetect. The source code is currently not available, but will be at some point. If we need to re-compile the source, we can contact M. Sdika. 

## Steps to recompile

#### Preparation of released binaries

##### Compile in specific OS

###### Linux
- in Ferguson (username: neuropoly), use script ``install/make_binaries.sh``
- use the neurodebian VM in folder_shared/vm

###### Static compilation of isct_propseg

- Downoload [itk](https://itk.org/ITK/resources/software.html)
- Donwnload [VTK](http://www.vtk.org/download/)
- Get cmake (>= 2.8.12)
- Make sure that VTK and itk produce static lib in the cmake setup.
- Write step by step procedure here!

### OSX
- go to Monk (username: neuropoly), update SCT under code/spinalcordtoolbox/ and use script ``install/make_binaries.sh`` to create new binaries (modify script for only one binary).


#### ANTs

type: `` install/compile_ants.py -s XX``

N.B. if it does not work the 1st time, run it a 2nd time.



###### Requirements for CentOS

Important! To avoid memory issue, make sure enough memory is allocated to the VM (>8GB).
~~~
# install git and compiler
sudo yum install zlib
sudo yum install zlib-devel
sudo yum install gcc c++
sudo yum install cmake
# install SCT-specifics
sudo yum install unzip
# Install cmake
#sudo git clone https://cmake.org/cmake.git 
#cd cmake
#sudo ./bootstrap
#sudo make
#sudo make install
#cd ..
#mkdir bin
#cd bin
# Install ANTs
git clone git://github.com/stnava/ANTs.git
mkdir antsbin
cd antsbin
ccmake ../ANTs
# (type "c", “c” and then “g” )
sudo make -j 4
~~~
N.B. It does crash sometimes. Just re-launch make and it will start from the latest build.

#### DIY

If you want to build your binaries, as of 2017-12-05, you're on your own, but we are working (#1526) on handling bundled vs. system dependencies and building the binaries as part of the installation process (using distribution packages and ultimately setuptools). Feel free to contribute!

</details>