## CLI script documentation

### Argparse

SCT uses `argparse` to document its scripts. Calling `<sct_script> -h` will bring up the help description for that script. These help descriptions are also displayed verbatim on the [Command-line Tools](https://spinalcordtoolbox.com/en/stable/user_section/command-line.html) page of the documentation. This is done using the `sphinxcontrib.programoutput` package. 

Updating the text of help descriptions should be fairly straightforward. However, if you are adding new arguments or changing argparse functionality, you should refer to the [Argparse conventions](https://github.com/neuropoly/spinalcordtoolbox/wiki/Programming%3A-Argparse-usage-in-CLI-scripts) Wiki section for programming conventions.

### In-depth tutorials

SCT provides step-by-step usage examples for its CLI scripts. These can be found in the [Tutorials](https://spinalcordtoolbox.com/en/stable/tutorials/tutorials.html) section of the rendered documentation. Be sure to update these tutorials alongside any breaking changes to the functionality of scripts.

## Python API documentation

### Docstrings

Please follow the guidelines on the page [Info field lists](http://www.sphinx-doc.org/en/master/usage/restructuredtext/domains.html#info-field-lists) when writing docstrings. For example:

```python
def send_message(sender, recipient, message_body, [priority=1]):
   """
   Send a message to a recipient

   :param str sender: The person sending the message
   :param str recipient: The recipient of the message
   :param str message_body: The body of the message
   :param priority: The priority of the message, can be a number 1-5
   :type priority: integer or None
   :return: the message id
   :rtype: int
   :raises ValueError: if the message_body exceeds 160 characters
   :raises TypeError: if the message_body is not a basestring
   """
```

Formatting docstrings this way will allow Sphinx's `automodule` to automatically generate  API function descriptions. These are rendered on the [Python API](https://spinalcordtoolbox.com/en/stable/dev_section/api.html) page of the ReadTheDocs documentation website. 