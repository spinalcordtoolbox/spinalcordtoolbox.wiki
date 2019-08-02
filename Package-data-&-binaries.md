This page explains how to package data and binaries used by SCT, and how to upload them on the servers.

# Binaries

All binaries that SCT uses, e.g.: isct_antsApplyTransforms, isct_antsRegistration, isct_propseg.

~~~
# Put all binaries in a folder, e.g. "sct_binaries/", then go in it:
cd sct_binaries
# If you are on a mac, remove ugly OSX files:
rm ._*
find . -name '.DS_Store' -type f -delete
# make sure everything is executable
chmod 755 *
# compress data: IMPORTANT: To be run *within* the folder that contains all binaries
tar -czf sct_binaries.tar.gz *
# change permission
chmod 775 sct_binaries.tar.gz
# name binaries with appropriate date suffix and OS suffix, e.g.:
mv sct_binaries.tar.gz 20181205_sct_binaries_osx.tar.gz
~~~

- Upload on [OSF/bin (mirror 1](https://osf.io/6zbyf/) and [neuropoly wiki [downloads>sct] (mirror 2)](https://www.neuro.polymtl.ca/lib/exe/mediamanager.php?ns=&edid=wiki__text)
- Update links on sct_download_data

# Data, models and course material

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

- Upload on [OSF/data (mirror 1](https://osf.io/6zbyf/) and [neuropoly wiki [downloads>sct] (mirror 2)](https://www.neuro.polymtl.ca/lib/exe/mediamanager.php?ns=&edid=wiki__text)
- Update links on sct_download_data
