# API layer vs Application layer
Spinalcordtoolbox offers the following:
- A set of high level tools located in `spinalcordtoolbox/scripts`
- A low-level API located in `spinalcordtoolbox/spinalcordtoolbox`


## High-level layer (scripts)
These scripts are mostly API wrappers providing convenience functionality to users. Applications developed using the API should go here.

### What goes here
- Stuff dealing with user input (parsing of options, sanitization)
- High-level logic of script
- Stuff dealing with files, paths, converting data in the right format

### What does not go here
- Any core/business logic related to processing/analysis

## Low-level layer (API)
The API contains the business logic of the toolbox and should be implemented in a way that makes it useful to be consumed by applications.
The API should not be aware of what is happening at a higher level (e.g application layer)

### What goes here
- Business logic, processing, imaging, analysis, etc
- Low-level utility stuff (e.g convert an image from a certain format to another)

### What does not go here
- Imports of code from the application layer!
- High level utilities


API code should be called via shared memory and not via subprocess calls.
Example:

```python
from spinalcordtoolbox.image import Image
```

Or alternatively:
```python
import spinalcordtoolbox.image as image
```