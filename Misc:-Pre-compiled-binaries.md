> **Note:** This page used to be three separate pages (`Binaries compilation`, `Compile binaries`, `Package data and binaries`). They have been quickly merged for the sake of Wiki organization, but this page should be rewritten to address any duplicated/oudated information.

# Pre-compiled binaries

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

# How to compile binaries

This page explains how to package data and binaries used by SCT. 

## Package Binaries

All binaries that SCT uses, e.g.: isct_antsApplyTransforms, isct_antsRegistration, isct_propseg.

~~~
# Put all binaries in a folder, e.g. "sct_binaries/", then go in it:
cd sct_binaries
# If you are on a mac, remove ugly OSX files:
rm ._*
find . -name '.DS_Store' -type f -delete
# make sure everything is executable
chmod 755 *
# compress data: IMPORTANT: To run *within* the folder that contains all binaries
tar -czf sct_binaries.tar.gz *
# change permission
chmod 775 sct_binaries.tar.gz
# name binaries with appropriate date suffix and OS suffix, e.g.:
mv sct_binaries.tar.gz 20181205_sct_binaries_osx.tar.gz
~~~

## Data, models and course material

Example: sct_example_data, sct_testing_data, sct_course-beijing19

The procedure is:
- Put files in folder (e.g., `sct_example_data`)
- If you are on a mac, remove ugly OSX files
````
find . -name '._*' -type f -delete
find . -name '.DS_Store' -type f -delete
````
- Go in parent directory (`cd ..`) and type: 

````
zip -r DATE_sct_example_data.zip sct_example_data
````

## Upload to server

Once you've generated the packages:
- Upload them on:
  - Mirror 1: [OSF/data](https://osf.io/6zbyf/) (if you do not have an account, as jcohenadad);
  - Mirror 2: [neuropoly wiki (downloads>sct)](https://www.neuro.polymtl.ca/lib/exe/mediamanager.php?ns=&edid=wiki__text) (all neuropoly members have an account with write permissions)
- Update links on `sct_download_data`