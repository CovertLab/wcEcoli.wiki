## Migration to Python 3
See [these Google Slides](https://docs.google.com/presentation/d/1xwVHjpQsRTGLdaIpPDNjKPQFtp7mBNfn7oTWK4Kct30/edit?usp=drivesdk) for our plan overview for migrating to Python 3 and adding mypy type hints to help catch problems in the migration and elsewhere (esp. with the string to unicode vs. bytes change).

It looks like this:

```python
def emphasize(message):
  # type: (str) -> str
  """Construct an emphatic message."""
  return message + '!'
```

## Type hints
A few type hints -- esp. one per function definition -- can go a long way to catching problems and documenting types.

[PyCharm](https://www.jetbrains.com/help/pycharm/type-hinting-in-product.html) checks types interactively, while you edit. You don't need any other tools to check types. See [Python Type Checking (Guide)](https://realpython.com/python-type-checking/).

Batch programs [mypy](https://github.com/python/mypy/) and [pytest](https://github.com/google/pytype) are other ways to check types, particularly in Continuous Integration builds.

[Typeshed](https://github.com/python/typeshed) is a repository for "stub" files that associate type definitions with existing libraries. It's bundled with PyCharm, mypy, and pytype. It does not have types for Numpy.

## Types for Numpy
There are experimental [type stubs in the numpy repo](https://github.com/numpy/numpy-stubs) that defines types for `dtype` and `ndarray`.

Q. Does it support ndarray dimensions or element types?

[TODO] Document how to install these stubs.
