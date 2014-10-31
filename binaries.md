### Compile in specific OS

Linux
- use VM Ubuntu located under network account "sct" at Poly.

OSX
- use maverick --> TODO: define station/procedure


### ANTs
~~~
git clone git://github.com/stnava/ANTs.git
mkdir antsbin
cd antsbin
ccmake ../ANTs
~~~
then go into cmake and type “c” and then “g”  then exit back to the
terminal.   then:
~~~
make -j 4
~~~

to update an existing ANTs install, delete the `antsbin` folder, go to the ANTs directory and type `git pull origin master`. Then do what is described above.
