## Dash

We follow the following convention:

- Use **single dash** on string flags:
```python
parser.add_argument('-i',
                        metavar='IMAGE',
                        help='Input image #1 (mandatory)',
                        required=True)
```