## Dash

We follow the following convention based on the [discussion here](https://github.com/neuropoly/spinalcordtoolbox/pull/2658#discussion_r413459855):

- Use **single dash** on string flags:
```python
parser.add_argument('-i',
                        metavar='IMAGE',
                        help='Input image #1 (mandatory)',
                        required=True)
```