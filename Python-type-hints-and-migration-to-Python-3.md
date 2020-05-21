## Migration to Python 3
See [these Google Slides](https://docs.google.com/presentation/d/1xwVHjpQsRTGLdaIpPDNjKPQFtp7mBNfn7oTWK4Kct30/edit?usp=drivesdk) for our plan overview for migrating to Python 3 and adding mypy type hints to help catch problems in the migration and elsewhere (esp. with the string to unicode vs. bytes change).

**TODO:** Specifically how to use type hints in Python 2 & 3 compatible code to catch problems with bytes vs. unicode strings?

### Main References
  * [style-guide.md#type-hints](https://github.com/CovertLab/wcEcoli/blob/master/docs/style-guide.md#type-hints) -- our notes on using Python type hints including numpy stubs.
  * [Porting Python 2 Code to Python 3](https://docs.python.org/3/howto/pyporting.html).
  * [What's New in Python](https://docs.python.org/3.9/whatsnew/index.html).
  * [The "six" compatibility library](https://pythonhosted.org/six/).
  * [Python's "Future" conversion tool](http://python-future.org/automatic_conversion.html).

### FYI: Additional References
  * [Why Python 3 exists](https://snarky.ca/why-python-3-exists/)
    * Text vs. binary data in Python 2 is an error prone mess. Mixing encoded and unencoded text is unreliable and confusing, e.g. both `str` and `unicode` types have `.encode()` and `.decode()` methods. Python predates the Unicode standard. Inconsistent unicode handling, e.g. in a script vs. interactive interpreter; also `open().read()`.
    * Python 3 fixes that problem by separating unicode text from binary bytes as separate types. The new scheme is the "Unicode sandwich," "bytes in I/O; unicode in all the app code in between." However, the Python team threw in a lot of other incompatible changes. Big mistake! They won't do that again.
  * [The Unicode HOWTO](https://docs.python.org/3.7/howto/unicode.html#unicode-howto).
  * [Nick Coghlan's Python Notes](http://python-notes.curiousefficiency.org/en/latest/python3/index).
  * [The Story of Python 2 and 3](https://linuxacademy.com/blog/linux/the-story-of-python-2-and-3/).
  * [Ned Batchelder’s Pragmatic Unicode talk/essay](https://nedbatchelder.com/text/unipain.html)
  * [Supporting Python 3: An in-depth guide](http://python3porting.com/).
  * [differences](http://python3porting.com/differences.html).
  * [@twouters’s old TransitionToPython3 wiki](https://wiki.corp.google.com/twiki/bin/view/Main/TransitionToPython3).
  * [What's New in Python for really comprehensive and exhaustive documentation about all language changes since Python 2.7](https://docs.python.org/3/whatsnew/index.html).
  * [Conservative Python 3 Porting Guide.](https://portingguide.readthedocs.io/en/latest/).
  * From Dropbox, [Incrementally migrating over one million lines of code from Python 2 to Python 3](https://blogs.dropbox.com/tech/2019/02/incrementally-migrating-over-one-million-lines-of-code-from-python-2-to-python-3/)
    * Don't use unicode literals.
    * Use Mypy type checks, unit tests, and `Py2 -3` in CI to check for backsliding esp. on unicode/bytes types.
  * [Python 3 for Scientists](https://python-3-for-scientists.readthedocs.io/en/latest/).

## Strategy

  * Adopt all the `__future__` imports.
    * Division is the challenging one. It's mostly in use already, with the big exception that `wholecell/utils/units.py` has truediv turned off for its callers due to [Issue #433](https://github.com/CovertLab/wcEcoli/issues/433).
  * Adopt Python 3 compatible libraries.
    * The pips should now be Python 3 compatible, but they aren't all clearly marked that way.
    * Finish adopting `subprocess32` in place of `subprocess`. It's a back-port of the Python 3 `subprocess` with improvements and bug fixes in process launching.
  * Incrementally convert to Python 3 compatible syntax and semantics. Use a tool like "future" to do much of the conversion. As we ratchet up the Python 3 compatibility, let everyone know and update the checker tool configuration.
    * Use a checker tool in CI to catch backsliding on Python 3 compatibility changes.
  * Add type hints, esp. for the `str`, `bytes`, `unicode`, and `basestring` types and the `AnyStr` type hint.
    * Add a type checker in CI, most likely [pytest](https://github.com/google/pytype) (see below).
  * Drop support for Python 2.
  * Phase out use of the "six" compatibility library.


## Type hints
Type hints look like this:

```python
def emphasize(message):
  # type: (str) -> str
  """Construct an emphatic message."""
  return message + '!'
```

A few type hints -- esp. one per function definition -- can go a long way to catching problems and documenting types.

[PyCharm](https://www.jetbrains.com/help/pycharm/type-hinting-in-product.html) checks types interactively, while you edit. You don't need any other tools to check types. See [Python Type Checking (Guide)](https://realpython.com/python-type-checking/).

Batch programs [mypy](https://github.com/python/mypy/) and [pytest](https://github.com/google/pytype) are other ways to check types, particularly in Continuous Integration builds (CI).

[Typeshed](https://github.com/python/typeshed) is a repository for "stub" files that associate type definitions with existing libraries. It's bundled with PyCharm, mypy, and pytype. It does not have types for Numpy.

## Types for Numpy

There are experimental type stubs in the numpy repo [numpy-stubs](https://github.com/numpy/numpy-stubs)
that define types for `dtype` and `ndarray`. It's not fancy but it does catch some mistakes and it
improves PyCharm autocompletion. Hopefully the numpy team will improve these stubs, but numpy is more
flexible with types than the type system is unlikely to handle.

With this stub file, you can write type hints like `np.ndarray` and `np.ndarray[int]`.
It doesn't have a way to express array shape so that still goes into a docstring.

```python
import numpy as np

def f(a):
    # type: (np.ndarray[float]) -> np.ndarray[int]
    return np.asarray(a, dtype=int)
```


The wcEcoli project includes numpy-stubs.

To install more stub files:
1. Copy them into a `stubs/` directory in the project.
2. Mark the `stubs/` directory as a source root in PyCharm by choosing **Mark Directory as | Sources Root**
from the directory's context menu.
