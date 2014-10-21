### script organization

- class param_default
- main(param_default)
  - param = param_default
  - get user input --> param
  - call module my_function(param)
- my_function(param)
  - do stuff
- usage()
  - refer to param_default

### usage() & errors
- if user enters -h --> usage() without error
- if user enters no parameter --> usage() without error
- if user enters params that are wrong --> usage() with error.

example from sct_create_mask:
~~~
    # Check input parameters
    try:
        opts, args = getopt.getopt(sys.argv[1:], 'hf:i:m:o:r:s:v:')
    except getopt.GetoptError:
        usage()
    if not args:
        usage()
    for opt, arg in opts:
        if opt == '-h':
            usage()
        elif opt in '-f':
            param.shape = arg
        elif opt in '-i':
            param.fname_data = arg
        elif opt in '-m':
            param.method = arg
        elif opt in ('-o'):
            param.fname_out = arg
        elif opt in '-r':
            param.remove_tmp_files = int(arg)
        elif opt in '-s':
            param.size = int(arg)
        elif opt in '-v':
            param.verbose = int(arg)
~~~

### modules



### output files

