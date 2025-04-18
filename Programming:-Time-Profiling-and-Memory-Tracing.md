Due to the many calls and functions interacting together in a single SCT run, its often tricky to identify where your model's time is being consume, or what parts of the programming are eating up your computers memory. This is made trickier by SCT's comparability launcher, which runs SCT within a sub-shell, hiding its internal functionality from external tools (such as [MemRay](https://github.com/bloomberg/memray)). To work around this, SCT provides its own suite of internal utilities instead:

# Time Profiling

As of SCT 7.0, the total runtime of any command-line tool in SCT will report its total runtime (in seconds) automatically at the end of the program:

```
$ sct_deepseg spinalcord
...
Total runtime; 1325.163 seconds.
```

If you need runtime spent within each function within SCT, however, you can add the `-profile-time` argument instead:
```
$ sct_deepseg spinalcord -profile-time
...
Saved time profiling results to '/path/to/this/script/time_profiler_results.txt'.
Total runtime; 1325.163 seconds.
```

As the output suggests, this produces a human-readable text file called `time_profiler_results.txt` which details the cumulative runtime spent in each function during the SCT run. If you want the output placed somewhere specific, you can specify a path to a file or directory as well:

```
$ sct_deepseg spinalcord -profile-time ~/documents/profiler_results.txt
...
Saved time profiling results to '/user.name/home/documents/time_profiler_results.txt'.
Total runtime; 1325.163 seconds.
```

You can also request the output be binary (for use with a visualizer, such as `snakeviz`) by setting the output's extension to be `.prof`:

```
$ sct_deepseg spinalcord -profile-time timing_results.prof
...
Saved time profiling results to '/path/to/this/script/timing_results.prof'.
Total runtime; 1325.163 seconds.
```

# Memory Tracing

**NOTE: Currently WIP, likely to be extended in future versions of SCT**

If you want to trace memory use throughout the SCT program, simply add the `-trace-memory` argument to the call:

```
$ sct_deepseg spinalcord -trace-memory
...
Saved peak memory result to '/path/to/this/script/peak_memory.txt'.
Total runtime; 1325.163 seconds.
```

As the above implies, by default `-trace-memory` will only save and report the peak memory use across the entire run. However, if the program has any `snapshot_memory()` calls within it (added by you during testing, or from other devs), the memory use at that point in time will also be captured and saved; these results are placed in a second file within the same directory:

```
# `sct_deepseg_traced` does not actually exist; it's just a placeholder for a method w/ `snapshot_memory` calls
$ sct_deepseg_traced spinalcord -trace-memory
...
Saved peak memory result to '/path/to/this/script/peak_memory.txt'.
Saved memory snapshot results to '/path/to/this/script/memory_snapshots.txt'
Total runtime; 1325.163 seconds.
```

Similar to `-profile-time`, you can specify where these files will be placed by providing a path to a directory (which will be created if it doesn't already exist):

```
# `sct_deepseg_traced` does not actually exist; it's just a placeholder for a method w/ `snapshot_memory` calls
$ sct_deepseg_traced spinalcord -trace-memory ~/memtrace/
...
Saved peak memory result to '/user.name/home/memtrace/peak_memory.txt'.
Saved memory snapshot results to '/user.name/home/memtrace/memory_snapshots.txt'
Total runtime; 1325.163 seconds.
```