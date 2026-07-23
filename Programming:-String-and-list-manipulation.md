After [SCT#5264](https://github.com/spinalcordtoolbox/spinalcordtoolbox/pull/5264):

* Avoid using `+` and `+=` for string and list manipulation.
  * For strings:
    * If the number of items in the string is fixed, use [f-strings](https://docs.python.org/3/reference/lexical_analysis.html#formatted-string-literals). Note that f-strings support [format specifications](https://docs.python.org/3/library/string.html#format-specification-mini-language) which can be used for left or right justification, zero padding, etc. If the string is long, use the fact that [Python concatenates adjacent string literals](https://docs.python.org/3/reference/expressions.html#string-literal-concatenation) to break the string across multiple lines. Don't forget to include a space or newline character at the end of each intermediate string.
    * If the number of items varies, build up a list of strings then use/return `"".join(parts)` at the end.
  * For lists:
    * To add a single item, use `list.append()`.
    * To add multiple items, use `list.extend()`. Note that this function accepts arbitrary iterators.
    * **Exception:** don't mutate a list that was passed in as a function argument. In that case, either make a copy or use `+` (once) before doing `list.append()` or `list.extend()`.
    * When defining a new list, you can use iterable unpacking, like `[1, 2, 3, *some_list, x, y]`, to avoid separately creating and modifying a list.
* Avoid using [`str.format()`](https://docs.python.org/3/library/stdtypes.html#str.format): just use f-strings directly.
* Avoid using [`%`-style string formatting](https://docs.python.org/3/library/stdtypes.html#printf-style-string-formatting): use f-strings instead.
  * **Exception:** the functions in the [`logging` module](https://docs.python.org/3/library/logging.html#logging.Logger.debug) expect a `%`-style format string, and separate arguments, so that the relatively expensive operation of string formatting can be avoided in certain situations. This isn't really applicable to SCT, but it's idiomatic so we allow it.