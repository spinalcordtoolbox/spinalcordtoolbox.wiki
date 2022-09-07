Spinalcordtoolbox offers the following:
- A set of high-level CLI tools located in `./spinalcordtoolbox/scripts`
- A low-level API modules located in `./spinalcordtoolbox`


## High-level layer (CLI scripts)

These scripts are mostly wrappers around API modules and functions, which helps make the API more convenient to use for our non-developer userbase. 

#### What goes here
- Stuff dealing with user input (parsing of options, input sanitization)
- High-level logic of script
- Stuff dealing with files, paths, converting data in the right format
   - Ideally, all filepaths would be processed and converted to `Image` objects before being passed to API functions.
- The use of `printv` for coloured/formatted status messages.
- The use of `parser.error` for input errors, or the use of `printv(type='error')` for non-argument errors.

#### What does not go here
- Any core/business logic related to processing/analysis

## Low-level layer (API modules)
The API contains the business logic of the toolbox and should be implemented in a way that makes it useful to be consumed by applications.
The API should not be aware of what is happening at a higher level (e.g application layer)

#### What goes here
- Business logic, processing, imaging, analysis, etc
    - Ideally, all processing would be done directly on Image objects, without any filepath-based saving/loading.
- Low-level utility stuff (e.g convert an image from a certain format to another)
- The use of `logging` for status messages.
- The use of appropriately-typed `Exceptions` for errors.

#### What does not go here
- Imports of code from the application layer!
- In other words, API code should be called via shared memory and not via subprocess calls:

```python
# Acceptable: Importing the actual function/class from the API module
from spinalcordtoolbox.image import Image
im_in = Image(fname_in).change_type('uint8')

# Acceptable: Importing the module, then accessing the function/class via the module
import spinalcordtoolbox.image as api_image
im_in = api_image.Image(fname_in).change_type('uint8')

# Unacceptable: Importing an entire SCT CLI script
from spinalcordtoolbox.scripts import sct_image
sct_image.main('-i', fname_in, '-type', 'uint8')

# Unacceptable: Using a subprocess to run an entire SCT CLI script
from spinalcordtoolbox.utils.sys import run_proc
run_proc(f"sct_image -i {fname_in} -type uint8")
```