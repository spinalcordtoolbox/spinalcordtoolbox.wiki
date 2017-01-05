Most file OS commands can be found [here (shutils)](https://docs.python.org/2/library/shutil.html) and [here (os)](https://docs.python.org/2/library/os.html)

# Moving away from sct.run and other system call:
* Copy a file: `cp filename path` --> `shutil.copy(filename, path)`
* Delete a file: `rm path_to_file` --> `os.remove(path_to_file, ignore_errors=True)`
* Delete a folder (only) recursively: `rm -rf path` --> `shutil.rmtree(path, ignore_errors=True)`
* Get environment variable: `status, path_sct = commands.getstatusoutput('echo $SCT_DIR')` --> `path_sct = os.environ.get('SCT_DIR')`
* Rename a file: `mv filename1 filename2`--> `os.rename(filename1, filename2)`