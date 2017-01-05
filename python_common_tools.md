Most file OS commands can be found [here (shutils)](https://docs.python.org/2/library/shutil.html) and [here (os)](https://docs.python.org/2/library/os.html)

# Alternatives to Unix commands:
* `cp filename path` --> `shutil.copy(filename, path)`
* `rm path_to_file` --> `os.remove(path_to_file, ignore_errors=True)` (removing file)
* `rm -rf path` --> `shutil.rmtree(path, ignore_errors=True)` (for removing folder recursively only)
* `status, path_sct = commands.getstatusoutput('echo $SCT_DIR')` --> `path_sct = os.environ.get('SCT_DIR')` (get environment variable)
* `mv filename1 filename2`--> `os.rename(filename1, filename2)` (rename a file)