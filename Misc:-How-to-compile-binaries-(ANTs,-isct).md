# Pre-compiled binaries

Currently, SCT depends on 8 total external C++ tools that must be pre-built and packaged:

* 4/8: `ANTs` binaries we borrow from the external ANTs package.
* 2/8: `ctrDetect` binaries we borrow from an external contributor to SCT.
* 2/8: `isct_` binaries (from the `spinalcordtoolbox/dev` folder).

These binaries are currently built to target 3 different operating systems:

1. Linux
2. macOS
3. Windows

Compiling and packaging these binaries is tedious and error-prone. So, to improve the process, the build and packaging steps have been automated via GitHub Actions workflows. That way, you can use virtual machines to rebuild the binaries whenever you'd like.

## `ANTs` binaries

ANTs is a collection of dozens of command line tools for medical image processing. Of these dozens of tools, SCT uses only 4:

* `antsApplyTransforms`
* `antsRegistration`
* `antsSliceRegularizedRegistration`
* `antsComposeMultiTransform`

These binaries are built using the [`spinalcordtoolbox/build_ANTs`](https://github.com/spinalcordtoolbox/build_ANTs) repository. 

## `ctrDetect` binaries

These binaries were pre-compiled by a collaborator (M. Sdika) and are available at https://www.creatis.insa-lyon.fr/site7/en/ctrDetect.

## 


> Note: This page was recently rewritten to explain the automated build process. To view the previous contents, click the dropdown below.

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