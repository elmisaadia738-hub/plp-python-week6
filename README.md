# Week 6 Assignment: Safe Tools

- `safe_tools.py` defines and demonstrates safe division, integer conversion, and dictionary lookup using specific exception handlers.
- `README.md` describes the assignment and why invalid number text needs an exception handler.

An `if` check can inspect a value's contents, but it cannot convert arbitrary text such as `abc` into an integer. Calling `int("abc")` raises a `ValueError`, so `try`/`except` handles that conversion failure.
