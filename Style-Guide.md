Simply put, the style guide priorities are:

1. Follow the style of the current IDLE codebase.
1. Follow [the style in PEP 8](https://www.python.org/dev/peps/pep-0008/). (Including using snake_case instead of camelCase for variables.)

**All** functions/methods should have docstrings that detail their parameters, the expected types for the parameters, the return value, and the types for the return value.

[Doctests](http://pythontesting.net/framework/doctest/doctest-introduction/) should be used inside docstrings.