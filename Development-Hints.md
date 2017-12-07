# Testing Environments

Since SCT can be installed in 2 ways (from git and from a package), and bugs may arise in untested configurations, to do more exhaustive testing:

* Test in-place installation (default way to install within a git checkout)  
  Eg.  
 ```bash
 SCT_INSTALL_TYPE=in-place add_to_path=no change_default_path=yes ./install_sct -d -b -m
 ```

* Test package installation (this is how releases are handled)  
  Eg.  
 ```bash
 SCT_INSTALL_TYPE=package add_to_path=no change_default_path=yes ./install_sct -d -b -m
 ```

# Running from source

An item on the roadmap is to run SCT without using bundled components.
As of 2017-12-05 this is not fully working and unsupported, but users can do (provided they have installed all the dependencies on their system):

```bash
# Create extension-less, launcher-less scripts in bin/
for file in $SCT_DIR/scripts/*.py; do
  echo ln -sf $SCT_DIR/scripts/$(basename ${file}) $SCT_DIR/bin/$(basename ${file//.py/});
done
export SCT_DIR="$HOME/code/spinalcordtoolbox"

# Add to PATH
PATH+=":${SCT_DIR}/bin"

# Enable "import spinalcordtoolbox"
export PYTHONPATH="$SCT_DIR"
```
