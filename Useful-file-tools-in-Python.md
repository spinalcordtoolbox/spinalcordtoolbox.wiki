Most file commands can be found [here](https://docs.python.org/2/library/shutil.html) and [here](https://docs.python.org/2/library/os.html)

# Most common file commands 
* `cp filename path` --> `shutil.copy(filename, path)`
* `rm -rf path` --> `shutil.rmtree(path, ignore_errors=True)`