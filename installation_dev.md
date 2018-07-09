# Developer installation

## Code checkout

If you're a project member, you should have ssh/https access to github.com/neuropoly:
```sh
git clone git@github.com:neuropoly/spinalcordtoolbox.git
```

Else, feel free to fork the project on github and checkout your fork:
```sh
git clone git@github.com:zougloub/spinalcordtoolbox.git
```

Or even just do an anonymous clone:
```sh
git clone git://github.com/neuropoly/spinalcordtoolbox.git
```

## Installation of Toolbox Dependencies

SCT bundles some data, rarely-compiled binaries, and even a complete Python installation.
When necessary, you can install this by doing:

~~~
cd spinalcordtoolbox
./install_sct
~~~