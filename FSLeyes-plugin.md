To test FSLeyes plugin during development, it is easier to invoke FSLeyes programmatically from a script, rather than run a script from FSLeyes. This way, it is easier to follow the normal development workflow.

To do that, install FSLeyes from source via [pip](https://pypi.org/project/fsleyes/) or [conda](https://anaconda.org/conda-forge/fsleyes). Then, within your script, you can initialise a FSLeyes runtime using something like the example [here](https://git.fmrib.ox.ac.uk/snippets/21).

You can find some developer documentation at the following URLS. The documentation is fairly comprehensive, although does not contain much in the way of high-level examples:

- https://users.fmrib.ox.ac.uk/~paulmc/fsleyes/apidoc/latest/
- https://users.fmrib.ox.ac.uk/~paulmc/fsleyes/fslpy/latest/

Useful doc for Python's wx module (used by FSLeyes):
- https://wxpython.org/presentations/OSCON2003/wxPython-OSCON2003-v5.pdf