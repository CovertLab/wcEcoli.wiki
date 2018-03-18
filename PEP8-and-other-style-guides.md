_I condensed the PEP8 and Google style guides here. Let's discuss which parts to adopt at a "flag day" or gradually. Maybe attach_ 👍🏾, 👎🏾, and ❓ _annotations. -- Jerry_


# Style Guides

* See https://www.python.org/dev/peps/pep-0008/
* See [Google's Python style guide](https://google.github.io/styleguide/pyguide.html)
* See our [March 12, 2018 meeting slides](https://docs.google.com/presentation/d/1pf6GQmMwbUoeASmNk1bmjYZ-PteJ0tSFH0v6P6vd5eE/edit#slide=id.g313d94100c_0_224)

The point of style guides is to reduce the likelihood of some bugs, increase code readability and familiarity, and make it easier for programmers to collaborate and merge code. But don't overdo consistency.

For each guideline, we can decide to:
1. Set an expectation. Point it out in code reviews.
2. Soft target. Don't sweat it in code reviews.
3. Don't adopt it.

and we can plan to:
1. Adopt it for new code.
2. Plan to change existing code gradually or rapidly.


Main PEP8 Style Guidelines to decide on
---------------------------------------
* Use 4 spaces per indentation level. Tabs should be used solely to remain consistent with code that is already indented with tabs.
  * Python 3 disallows mixing the use of tab and space indentation.
  * I turned off PyCharm's warning about tabs for the wcEcoli project. It still warns about mixed tabs and spaces.
  * `python -t sourcefile.py` to get warnings about code that illegally mixes tabs and spaces. Use -tt to make these be errors.
  * Using spaces is very common and avoids some tab/space bugs.

  ❓ (Travis) - still on the fence about tabs vs spaces but am inclined to go with PEP8 style to help with consistency when code is shared.  I think using a properly configured editor should make the transition seamless but I wonder what other people are thinking.

  👍🏾 (John) - Agree with Travis.  My main point of friction is that some editors interpret 'tab' as four spaces, but don't always delete the four spaces on 'backspace'.

* Use ASCII text in Python 2; UTF-8 in Python 3. Otherwise the file needs an encoding declaration.

* "Limit all lines to a maximum of 79 characters. Some teams use 99 characters. For flowing long blocks of text with fewer structural restrictions (docstrings or comments), the line length should be limited to 72 characters."

  [A standard line length aids editor window layout and diff displays, but bio simulations might have too many long names to aim for 79 characters. Personally I find it hard to stay within a hard limit but like to have a target. Why narrower lines for docstrings and comments? -- Jerry]

  ❓ (Travis) - I find breaking up lines can make the code a little harder to read especially if we're already a couple indents deep and with long variable names we typically have.  Do we run into any issues with diff displays with our current code and what's the actual character limit before our diffs start having issues?  If we do set a limit, I would prefer 99 or more

  ❓ (Jerry) - I think the only problem with long lines is having to scroll horizontally in some views ([example unified diffs](https://github.com/CovertLab/wcEcoli/pull/106/files/1f3de709955033b48598a34f0961de1862041bb7?diff=unified)) and having to read auto-wrapped lines in other views ([example split diffs](https://github.com/CovertLab/wcEcoli/pull/106/files/1f3de709955033b48598a34f0961de1862041bb7?diff=split)). Very minor problems. If the people editing a codebase aim for wildly different line lengths, that might be annoying.

  ❓ (John) - Agree that the 72 character thing is confusing, I've been trying it for a while and I don't see the benefit.  I've used 79 characters as a soft limit for a long time and I like it, but I'm OK with 99 characters.

* Don't use implicit relative imports (e.g. `import sibling` where `sibling` is in the same directory) because it doesn't work in Python 3.

  Instead use

      from . import sibling
      from path.to.mypkg import sibling
      from .sibling import example

* Put imports at the top of the file. Import separate modules on separate lines.

  Occasionally there are good reasons to break this rule, like `import pdb`.

  👍🏾 (Travis) - I think this is good and there are a few places, particularly analysis plots, where we do a terrible job with this.  Makes it much easier to see dependencies at the top.  Also for analysis plots, there's typically a set of imports that we do for all (or nearly all) scripts - would it make sense to dump those all in a file and import that?  It might obscure things a bit but would make imports simpler.

  (Jerry) - Lint/inspector tools might complain about relying on indirect imports except when importing a package where the `__init__.py` file imports all the modules in the package for you.

  👍🏾 (John) - A standard namespace for analysis scripts sounds great.  Caveat, I always confuse myself when trying to use `__init__.py` files.

* Avoid wildcard imports (`from <module> import *`).

* Use `if x is None:` or `if x is not None:` rather than `==` or `!=`, and likewise for other singletons like enum values (see pip enum34). It states a simpler aim. It's faster, esp. if it avoids calling a custom `__eq__()` method, and it might avoid exceptions or incorrect results in `__eq__(None)`.

* Prefer to use Python's implied line continuation inside parentheses, brackets and braces over a backslash for line continuation.

  👍🏾 (John) - 100% agree.

* Write docstrings for all public modules, functions, classes, and methods.

  This is a nice goal.

  👍🏾 (Travis) - might be worth it to go back and try to add some for functions that already exist but this should essentially be required for any new pushes.

  👍🏾 (John) - Yes, this is very important.  Even just a sentence would make much of the code comprehensible.  I think we should also reevaluate what is 'public' or 'private' - I tried to use `_leading_underscores` sensibly but the current framework was one of my first big OOP endeavors, and oftentimes the pattern was broken.

* Comments that contradict the code are worse than no comments.


Other PEP8 Style Recommendations
--------------------------------
* Recommendations for continuation indentation:

      foo = long_function_name(var_one, var_two,
                               var_three, var_four)
  or

      def long_function_name(
              var_one, var_two, var_three,
              var_four):
          print(var_one)

  PyCharm is configurable but it implements this indentation style by default, and using the Refactor command to rename "long_function_name" will suitably adjust the indentation of the continuation lines.

  ❓ (Travis) - I think the second is preferable because sometimes if we line up with the start of the parenthesis it limits the amount of space we have to work with and creates too many new lines.

  👍🏾 (John) - Agreed, I prefer the latter.  Often I'll try to group related arguments on one line.

* Prefer to put a line break before a binary operator, but after is also OK.

* Two spaces before an inline comment, then `# `.

  ❓ (John) - I don't quite get the logic on this one, except that without code formatting a `#` with one space on each side would look like an operator.  Inline comments are already so hard to fit on a line that adding one more character sounds irritating.

* Two blank lines between top-level definitions, one blank line between method definitions. Other blank lines sparingly.

  ❓ (John) - I'm pretty aggressive with whitespace, it helps me with readability.

* Import order: standard library imports, blank line, third party imports, blank line, local imports.

* Prefer absolute to relative imports. [The Google style guide says never use relative imports.]

* Order:

      """Module docstring."""
      from __future__ import ...
      __all__ = ['a', 'b', 'c']  # and other "dunder" settings like __version__ and __author__
      imports
      code

* `"""Doc strings in triple quotes."""` whether it's one line or many. The `"""` that ends a multiline docstring should be on a line by itself.

* Spacing like this (see the PEP8 doc for explanation):

      spam(ham[1], {eggs: 2, salsa: 10})
      foo = (0,)
      if x == 4: print x, y; x, y = y, x  # but multiple statements on the same line are generally discouraged
      ham[1:9], ham[1:9:3], ham[:9:3], ham[1::3], ham[1:9:]
      ham[lower+offset : upper+offset]
      spam(1) < spam(2)
      dct['key'] += lst[index]
      x = 1
      long_variable = (3, 10)
      c = magic(real=1.0, imag=10.5)
      def munge(input: AnyStr, sep: AnyStr = None, limit=1000): ...  # Space around keyword arg `=` when there's an annotation.
      hypot2 = x*x + y*y

  Avoid trailing whitespace. A backslash followed by a space and a newline does not count as a line continuation marker.

  Consider whitespace around the lower priority operators. Put zero or one space on both sides of a binary operator (ignoring indentation).

  ❓ (John) - I prefer more spaces to less.  As with line-breaks I tend to use white space to group ideas together, so smaller ideas in a larger expression will sometimes get no spaces.  I don't think I will ever become accustomed to having no spaces around keyword arguments.

* Avoid compound statements on one line.

      if foo == 'blah': do_something()

* Comments should be complete sentences. The first word should be capitalized unless it's an identifier that begins with a lower case letter.

* `ClassName, __mangled_class_attribute_name, decorator_name, ExceptionName (usually ends with "Error"), function_name, function_parameter_name, GLOBAL_CONSTANT_NAME, global_var_name, instance_var_name, _internal_name, local_var_name, method_name, module_name, package` (underscores are discouraged).
    * Public names follow conventions for usage rather than implementation.
    * `yield_` with a trailing "_" to avoid conflicting with a Python keyword.
    * Don't invent `__double_leading_and_trailing_underscore__` special names.
    * Always use `self` for the first argument of an instance method and `cls` for the first argument of a class method.
    * Maybe use the function_name convention for a class that's primarily used as a callable, e.g. a decorator.
    * Don't use `l`, `O`, or `I` for single character variable names.
    * `mixedCase` variables only where that's already the prevailing style.
    * Should we make exceptions for scientific conventions like `Kcat` and math conventions like matrix `M`?
        * John: In favor of the naming conventions. `k_cat` or even better `catalytic_rate`, and any name is better than a single letter.
    * Avoid using properties for expensive operations. The attribute notation suggests it's cheap.

* Documented interfaces are considered public, unless the documentation says they're provisional or internal. Undocumented interfaces are assumed to be internal.

  ❓ (John) - I'm a bit fuzzy on what is considered an 'interface' in Python.

* The `__all__` attribute is useful for introspection.

Programming tips:

* `if x is not None` is more readable than `if not x is None`.
* When implementing ordering operations with rich comparisons, it's best to implement all six operations or use the `functools.total_ordering()` decorator to fill them out.
* Use `def f(x): return 2*x` instead of `f = lambda x: 2*x` for more helpful stack traces.
* Derive exceptions from Exception rather than BaseException unless catching it is almost always the wrong thing to do.
* When designing and raising exceptions aim to answer the question "What went wrong?" rather than only indicating "A problem occurred."
* In Python 2, use `raise ValueError('message')` instead of `raise ValueError, 'message'` (which is not legal in Python 3).
* Use the bare `except:` clause only when printing/logging the traceback.
* Use the form `except Exception as exc:` to bind the exception name.
* Limit a `try` clause to a narrow range of code so it only doesn't bury totally unexpected exceptions.
* Use a `with` statement or try/finally to ensure cleanup gets done. For a file-like object that that doesn't support the `with` statement, use `with contextlib.closing(urllib.urlopen("https://www.python.org/")):`.
* In a subroutine, make either all or none of the `return` statements return an explicit value.

  👍🏾 (John) - I would go even stronger than this, and say that the return 'signature' should always be the same.  If the result needs to vary, use either a dictionary or an object (i.e. a `namedtuple`).  Further any sort of failure should raise an explicit exception.

* Use string methods instead of the string module. They're faster and have the same API as Unicode strings.
* String `.startswith()` and `.endswith()` are less error prone than string slicing.
* Use e.g. `isinstance(obj, int)` instead of `type(obj) is type(1)` to check an object's type. Use `isinstance(obj, basestring)` to accept both str and unicode.

  👍🏾 (John) - I'd like to generally avoid type-checking except to catch common errors.  To me, type-checking indicates that you should write a different function for the distinct input patterns.

* Use `a_string.join()` rather than looping over `a_string += stuff` to combine strings. It takes linear rather than n^2 time.



From Google's Python Style Guide
================================

See https://google.github.io/styleguide/pyguide.html

* Use pylint. [And/or PyCharm inspections.]
* Import packages and modules only, not names from modules.
* Use full pathnames to import a module; no relative imports to help prevent importing a package twice.
* Avoid global variables.
* Use the operator module e.g. `operator.mul` over `lambda x, y: x * y`. There's also `operator.itemgetter(*items)`, `operator.attrgetter(*attrs)`, and `operator.methodcaller(name[, args...])`.
* Don't use mutable objects as default values in a function or method definition.
* Use Python falsy tests for empty sequences and 0, e.g. `if sequence:` rather than `if len(sequence):` or `if len(sequence) > 0:`, but not for testing if a value is (not) `None`.
* Avoid features such as metaclasses, access to bytecode, on-the-fly compilation, dynamic inheritance, object reparenting, import hacks, reflection, modification of system internals, etc. [at least without compelling reasons].
* Use extra parentheses instead of backslash line continuation.
* Don't use parentheses in return statements or conditional statements except for implied line continuation or tuples. [PyCharm recommends `return x, y` over `return (x, y)`.]

  👎🏾 (John) - I personally have started using the latter since the output of the function will be a tuple, and the parentheses make that explicit.  I also *always* use parentheses when tuple unpacking.

* Write a doc string as a summary sentence, a blank line, then the rest.
* A function must have a docstring, unless it's: not externally visible, short, and obvious. Explain what you need to know to call it.
* Classes should have doc strings.
* Don't put code at the top level that you don't want executed when the file is imported, unit tested, or pydoc'd.



Other Recommendations
=====================
* It's common to write floating point literals like `1.0` or `0.1` rather than `1.` or `.1` for clarity, but NumPy uses `1.` and `0.1` so I guess we should follow suit.

  👍🏾 (John) - I strongly prefer 1.0 and 0.1; dangling periods look strange.

* (John) - `from __future__ import division` at the top of every file regardless of whether or not it is doing any division.  This is an extremely common (and typically silent) error to hit in Python 2.  Likewise, `//` for explicit integer division.  There are probably other `__future__` features we should consider to facilitate an eventual Python 3 transition, e.g. the `print()` function in place of the `print` statement.
