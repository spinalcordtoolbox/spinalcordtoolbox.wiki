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
