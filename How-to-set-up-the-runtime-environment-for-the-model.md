The [requirements.txt](https://github.com/CovertLab/wcEcoli/blob/master/requirements.txt) file contains terse setup instructions for a Python environment, mainly the package list to use with `pip install`. See the additional details, below.

On Sherlock, see `$PI_HOME/downloads/` for notes on downloading and compiling native code packages like NumPy and glpk. This is useful to add new packages or new versions.

## Development tools

Most of the team uses **Sublime Text 3** and **PyCharm Pro**.

Also install **git** and maybe the **GitHub Desktop app**.

On macOS, you need to have Xcode's command line tools to run the C compiler. Unless homebrew did that for you, run

    xcode-select --install

On macOS, use homebrew's `brew install` command to install

    pyenv
    pyenv-virtualenv
    pyenv-virtualenvwrapper
    glpk
    swig
    suite-sparse

swig is needed to install pip CVXcanon.
suite-sparse is needed for cvxopt to call glpk.

Tip: On macOS, **iTerm2** is much nicer than the built-in Terminal app.


## Setup Details

### pyenv tools

1. Install `pyenv`, `pyenv-virtualenv`, `pyenv-virtualenvwrapper`, `glpk`, `swig` (needed to install pip CVXcanon), and `suite-sparse` (if needed for `cvxopt` to call `glpk`). On Sherlock, these are already installed. Elsewhere, use your local package manager, e.g. brew on macOS.
2. Set `pyenv` and optionally `pyenv-virtualenv` to initialize in your shell login script (`.bash_profile` on Linux, `.profile` on macOS, etc.).
   - See [setup_using_python.md](https://github.com/CovertLab/ComputationalResources/blob/master/_sherlock/setup_using_python.md) and docs in the same directory about setting up this stuff including Linux modules, but beware that those docs are out of date, e.g. they're for now-obsolete Sherlock 1.0.
   - Example `.bash_profile` lines for Sherlock 2.0:

```
    module load wcEcoli/sherlock2

    export PYENV_ROOT="${PI_HOME}/pyenv"

    if [ -d "${PYENV_ROOT}" ]; then
        export PATH="${PYENV_ROOT}/bin:${PATH}"
        eval "$(pyenv init -)"
        eval "$(pyenv virtualenv-init -)"
    fi
```

   - Example `.profile` lines for macOS:

```
    export PYENV_ROOT=/usr/local/var/pyenv
    if which pyenv > /dev/null; then eval "$(pyenv init -)"; fi
    if which pyenv-virtualenv-init > /dev/null; then eval "$(pyenv virtualenv-init -)"; fi
```

   - Also consider (when you're not working on other Python projects):

```
    export PYTHONPATH="$HOME/wcEcoli:$PYTHONPATH"
```


## Create a pyenv

Note: When using pyenv and pip to install Python packages, note that some options may be needed like `PYTHON_CONFIGURE_OPTS="--enable-shared" pyenv install 2.7.15` and `CVXOPT_BUILD_GLPK=1 pip install -r requirements.txt --no-binary cvxopt`. It's not completely clear when to use them.

1. Install the relevant version of Python in pyenv if it's not already there, enabling shared (dynamic) libraries.

   Note: Before installing a new Python version on Sherlock, you might need to do [TODO: Should these be in module `wcEcoli/sherlock2`?]

```
    module load readline/7.0
    module load sqlite/3.18.0
```

or:

```
    export CPPFLAGS=-I/share/software/user/open/sqlite/3.18.0/include:/share/software/user/open/readline/7.0/include
```

to avoid

    WARNING: The Python readline extension was not compiled. Missing the GNU readline lib?
    WARNING: The Python sqlite3 extension was not compiled. Missing the SQLite3 lib?


```
  PYTHON_CONFIGURE_OPTS="--enable-shared" pyenv install 2.7.15
```

[If running the "small" unit tests (below) fails with an error that the loader can't load `.../pyenv/versions/.../lib/libpython2.7.a`, that means you didn't successfully enable the shared library.]

2. Create a pyenv and use it for the local directory.

```
  cd ~/wcEcoli  # or wherever your `wcEcoli` development directory is
  pyenv local 2.7.15
  pyenv virtualenv wcEcoli2  # <-- picking a new virtualenv name
  pyenv local wcEcoli2
```

3. Upgrade the installers.

```
  pip install --upgrade pip setuptools virtualenv wheel
```

4. For Sherlock, see `$PI_HOME/installation_notes/scipy_with_openblas.txt` on how to build and install `scipy` from source using a site.cfg file. The example site.cfg might not be optimal.
   - NOTE: A plain `pip install` might now suffice for scipy.
   - TODO: Try using conda to install packages, esp. scipy, Intel MKL, and other binary packages. Also try the Intel Distribution for Python.

5. Then install all the other packages listed in `requirements.txt`:

```
  CVXOPT_BUILD_GLPK=1 pip install -r requirements.txt --no-binary cvxopt
  pyenv rehash
```
   - **NOTE:** Per [#161](https://github.com/CovertLab/wcEcoli/issues/161), the backend for `matplotlib` might need to be changed from `TkAgg` to the default (or specifically to `agg`) in `$PYENV_ROOT/versions/wcEcoli2/lib/python2.7/site-packages/matplotlib/mpl-data/matplotlibrc`.
      1. This is only a problem when running under Fireworks. All the wcEcoli code expects to run in the `wcEcoli` directory and with that directory on the `PYTHONPATH`, but Fireworks `rlaunch rapidfire` sets the current working directory to its `launcher_...` subdirectory instead. `rlaunch singleshot` does not have that problem, manual runscripts do not have that problem, and I don't know about `qlaunch`.
      1. After installing or updating matplotlib, test if it can import pyplot:
      1. `cd` to a directory that does not have a `matplotlibrc` file, e.g. `wcEcoli/docs/`.
      1. Use the `pyenv version` command to verify that the pyenv `wcEcoli2` is active. (This should be fine if the current directory is a subdirectory of `wcEcoli` and if the latter has a `.python-version` file set via the command `pyenv local wcEcoli2`.)
      1. Start a python shell and type `import matplotlib.pyplot`
         * If it raised `ImportError: No module named _tkinter`, then edit the `.../site-packages/matplotlib/mpl-data/matplotlibrc` file, commenting out the line `backend : TkAgg`, then retest.
         * If it didn't raise an error, run `matplotlib.get_backend()` and check that it returns `'agg'` or similar.
   - **NOTE:** FireWorks can be slow when refreshing a firework that depends on a lot of other fireworks.
      * TODO: Test that this problem was fixed [by FireWorks 1.7.6](https://github.com/materialsproject/fireworks/commit/d9a71ac27cfd025af39f507137c407657e17dd38), thanks to [Travis' input](https://github.com/materialsproject/fireworks/pull/303). As of 2018-08-04, the test pyenv `wcEcoli3` has FireWorks 1.7.6.
      * Meanwhile, it can be alleviated by applying the following patch after `pip install`.  For FireWorks (1.6.0) the lines of interest are from 977-999 in `$PI_HOME/pyenv/versions/wcEcoli2/lib/python2.7/site-packages/fireworks/core/firework.py`:
```
# what are the parent states?
parent_states = [self.id_fw[p].state for p in self.links.parent_links.get(fw_id, [])]

completed_parent_states = ['COMPLETED']
if fw.spec.get('_allow_fizzled_parents'):
    completed_parent_states.append('FIZZLED')

if len(parent_states) != 0 and not all(s in completed_parent_states for s in parent_states):
    m_state = 'WAITING'

else:  # not DEFUSED/ARCHIVED, and all parents are done running. Now the state depends on the launch status
    # my state depends on launch whose state has the highest 'score' in STATE_RANKS
    m_launch = self._get_representative_launch(fw)
    m_state = m_launch.state if m_launch else 'READY'
    m_action = m_launch.action if (m_launch and m_launch.state == "COMPLETED") else None

    # report any FIZZLED parents if allow_fizzed allows us to handle FIZZLED jobs
    if fw.spec.get('_allow_fizzled_parents') and "_fizzled_parents" not in fw.spec:
        parent_fws = [self.id_fw[p].to_dict() for p in self.links.parent_links.get(fw_id, [])
                      if self.id_fw[p].state == 'FIZZLED']
        if len(parent_fws) > 0:
            fw.spec['_fizzled_parents'] = parent_fws
            updated_ids.add(fw_id)
```
Should be changed to:
```
completed_parent_states = ['COMPLETED']
if fw.spec.get('_allow_fizzled_parents'):
    completed_parent_states.append('FIZZLED')

# what are the parent states?
for p in self.links.parent_links.get(fw_id, []):
    if self.id_fw[p].state not in completed_parent_states:
        m_state = 'WAITING'
        break
else:  # not DEFUSED/ARCHIVED, and all parents are done running. Now the state depends on the launch status
    # my state depends on launch whose state has the highest 'score' in STATE_RANKS
    m_launch = self._get_representative_launch(fw)
    m_state = m_launch.state if m_launch else 'READY'
    m_action = m_launch.action if (m_launch and m_launch.state == "COMPLETED") else None

    # report any FIZZLED parents if allow_fizzed allows us to handle FIZZLED jobs
    if fw.spec.get('_allow_fizzled_parents') and "_fizzled_parents" not in fw.spec:
        parent_fws = [self.id_fw[p].to_dict() for p in self.links.parent_links.get(fw_id, [])
                      if self.id_fw[p].state == 'FIZZLED']
        if len(parent_fws) > 0:
            fw.spec['_fizzled_parents'] = parent_fws
            updated_ids.add(fw_id)
```

6. Compile the project's Cython code.

```
  make clean compile
```

Yes, it prints deprecation warnings.

7. Run the "small" unit tests.

```
  nosetests -a smalltest
```

### PyCharm setup

After building the pyenv and cloning the repo to a local directory, you can create a project in PyCharm.

* Select the project's Python interpreter: PyCharm > Preferences > Project: wcEcoli > Project Interpreter > Add > **Existing environment** > [navigate to something like `/usr/local/var/pyenv/versions/wcEcoli2/python`].
* Set Keyboard Shortcuts: Duplicate one of the available sets (e.g. "Mac OS X 10.5+"), then make changes to suit. A great change is to set Cmd-D (or Ctrl-D) for "Edit > Find > Add Selection for Next Occurrence". [This is like `find_under_expand` in Sublime Text. Cmd-G (or Ctrl-G) works like Sublime's `find_under_expand_skip`.]

[TODO] Notes on setting up code style, inspections, ...

#### Great PyCharm features to know

* Cmd-click (or Ctrl-click) a name to jump to its definition.
* Navigate > Class, Navigate > File, Navigate > Symbol -- jump to any class, file, or symbol defined in the project or its libraries. This supports "fuzzy matching" where you can type characters in the name to narrow down the list.
* Edit > Find > Find Usages -- find all references to the selected symbol.
* Double-press Shift -- search everywhere in the project.
* Refactor -- commands to do small code refactorings like rename a function or change its calling signature.
* Hit `F1` to get documentation on an identifier's definition.

[TODO] more...
