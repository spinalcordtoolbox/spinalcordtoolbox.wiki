SCT has a test that ensures that the import times of SCT's scripts is short (that way `sct_script -h` runs quickly).

If this test is repeatedly failing on your PR, then here is what you can do to debug the failing test:

```
pip install tuna
PYTHONPROFILEIMPORTTIME=1 YOUR_SLOW_SCRIPT_GOES_HERE -h 2> import.log
tuna import.log
```

The tuna graph will show you which imports are taking up the most time, and you can reduce those import times via lazy loading.