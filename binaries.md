### Compile in specific OS

Linux
- in Ferguson (username: neuropoly), use script ``install/make_binaries.sh``
- use the neurodebian VM in folder_shared/vm

OSX
- go to Evans (username: neuropoly), use script ``install/make_binaries.sh``


### ANTs
type: `` install/compile_ants.py -s XX``

N.B. if it does not work the 1st time, run it a 2nd time.

#### Requirements for CentOS

~~~
sudo yum install unzip
sudo yum install cmake
sudo yum install gcc
sudo yum install gcc-c++
sudo yum install zlib
sudo yum install zlib-devel
~~~


