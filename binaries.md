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

To minimize memory issue, install clang. Whole procedure here:
(also see https://sourceforge.net/p/advants/discussion/840261/thread/03703f94/?limit=25#b021/ad65):
~~~
# install git and compiler
sudo yum install git freeglut -y
sudo yum install freeglut-devel clang -y
sudo yum groupinstall "Development Tools" 
# install SCT-specifics
sudo yum install unzip
# Install cmake
sudo git clone https://cmake.org/cmake.git 
cd cmake
sudo ./bootstrap
sudo make
sudo make install
cd ..
mkdir bin
cd bin
# Install ANTs
git clone git://github.com/stnava/ANTs.git
mkdir antsbin
cd antsbin
ccmake ../ANTs
# (type "c", “c” and then “g” )
sudo make -j 4
~~~
N.B. It does crash sometimes. Just re-launch make and it will start from the latest build.

Maybe needed:
~~~
sudo yum install zlib
sudo yum install zlib-devel
sudo yum install gcc c++
~~~