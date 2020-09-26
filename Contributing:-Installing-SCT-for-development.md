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

SCT bundles some data, rarely-compiled binaries, and even a complete Python installation (through conda).
When necessary, you can install this by doing:

~~~
cd spinalcordtoolbox
./install_sct
~~~

## Using SCT's conda environment

To activate SCT's python, the following should be done:

~~~
source ${SCT_DIR}/python/etc/profile.d/conda.sh
conda activate venv_sct
~~~

Alternatively, if you are using PyCharm, you can configure your project interpreter to be this conda environment, too.

1. File > Settings > Project: spinalcordtoolbox > **Python interpreter**
2. Gear in top-right > **Show all**
3. `+` in top-right > **"Conda environment"** in top-left
4. Check "Existing environment", then set **Interpreter:** to `/home/joshua/Repos/spinalcordtoolbox/python/envs/venv_sct/bin/python`

If done correctly, you should be able to run/debug scripts using the same installation as the SCT scripts in your path. 

Comparable steps should be available for the IDE of your choice.