Any CLI which uses the `SCTArgumentParser.add_common_args()` will automatically have access to a number of profiling utilities, which you can use to assess how efficiently your program is running. At time of writing, the following profiling methods are supported:

## Time-Based Profiling

Using the `-timeit` flag when calling a CLI program will result in the total runtime of the program being reported once it concludes. If you want this to be run for all programs (without needing to provide the flag), you can instead set environment variable `SCT_TIMER` on your shell to be `1` (on bash-like shells, this can be done with `SCT_TIMER=1; export SCT_TIMER` to set the variable for the lifetime of the shell). 