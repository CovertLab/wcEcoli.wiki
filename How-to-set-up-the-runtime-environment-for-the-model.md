The [requirements.txt](https://github.com/CovertLab/wcEcoli/blob/master/requirements.txt) file contains terse setup instructions for a Python environment, mainly the package list to use with `pip install`. See the additional details, below.

On Sherlock, see `$PI_HOME/downloads/` for notes on downloading and compiling native code packages like NumPy and glpk. This is useful to add new packages or new versions.

## Development tools

Most of the team uses **Sublime Text 3** and **PyCharm Pro**.

Also install **git** and maybe the **GitHub Desktop app**.

On macOS, you need to have Xcode's command line tools to run the C compiler. Unless homebrew did that for you, run

    xcode-select --install

On macOS, use homebrew's `brew install` command to install [see the `requirements.txt` file for the current list]

    pyenv
    pyenv-virtualenv
    pyenv-virtualenvwrapper
    glpk
    openssl
    swig
    suite-sparse
    xz

#### Mojave: Update FUSE before upgrading to macOS Mojave. After installing Mojave, run `xcode-select --install` again.

#### Mojave: For macOS Mojave or higher (10.14+), see the "you will also need to install the additional SDK headers" instructions on [https://github.com/pyenv/pyenv/wiki/Common-build-problems](https://github.com/pyenv/pyenv/wiki/Common-build-problems)

Tip: On macOS, **iTerm2** is much nicer than the built-in Terminal app.


## Setup mods to fix Non-determinism Issues, Dec. 6, 2018

**Problem:** Per [Issue #196](https://github.com/CovertLab/wcEcoli/issues/196), the Fitter does not always produce consistent results from run to run (serial or parallel). The following modifications to the setup instructions seem to fix that problem.

**Background:** You can install different implementations of BLAS (Basic Linear Algebra Subprograms) and link NumPy and SimPy to call them.

   1. Linux might come with an unoptimized version of BLAS.
   2. MacOS comes with Apple's Accelerate. As of Dec. 5, 2018 OS 10.14.1 Mojave, it exhibits the Fitter non-determinism issues. See [#196](https://github.com/CovertLab/wcEcoli/issues/196).
   3. Intel provides [Math Kernel Library (MKL) and related software](https://software.intel.com/en-us/articles/installing-the-intel-distribution-for-python-and-intel-performance-libraries-with-pip-and) optimized for their CPUs. It seems to run a little faster than Accelerate and OpenBLAS, and their `tbb` tool should fix the "oversubscription" problem where multiple processes collectively request too many CPU cores. **But** as of Dec. 5, 2018, it exhibits the Fitter non-determinism issues. Eventually it'll fix that and become a good choice for speed and easier installation.

      Installation steps [usable _after_ they fix the non-determinism bugs]:

          pip uninstall numpy scipy scikit-learn -y  # if you have these standard packages installed
          pip install intel-numpy intel-scipy tbb4py

   4. OpenBLAS [release](https://github.com/xianyi/OpenBLAS/releases) 0.3.4 fixes several multi-threading bugs. This **does** seem to fix the non-determinism. But [0.3.4 has a macOS compatibility bug](https://github.com/xianyi/OpenBLAS/issues/1902). The fix is checked in release `0.3.5`, Soon we should be able to install it in one step:

          brew install openblas

      Meanwhile, the bug fix is in commit [701ea88347461e4c5d896765438dc870281b3834](https://github.com/xianyi/OpenBLAS/commit/701ea88347461e4c5d896765438dc870281b3834) of Monday Dec 3, 2018, so use these steps to compile it from source and install it somewhere [it does not usually belong on the compiler include path and the linker library path]:

          brew install gcc  # if you didn't have a gfortran compiler
          cd <the directory containing your git projects>
          git clone https://github.com/xianyi/OpenBLAS
          cd OpenBLAS
          git checkout v0.3.5
          make FC=gfortran
          sudo make PREFIX=/opt/OpenBLAS install  # pick another dir if you don't want to sudo

To install NumPy and SciPy on OpenBLAS:

   1. Download https://github.com/numpy/numpy/blob/master/site.cfg.example to your local file `~/.numpy-site.cfg`
   2. Uncomment and edit these openblas lines (naming the directory you installed it into) (or just save these lines; the rest of the downloaded file is just instructions and commented-out configuration choices):

          [openblas]
          libraries = openblas
          library_dirs = /opt/OpenBLAS/lib
          include_dirs = /opt/OpenBLAS/include

   3. Install numpy and scipy from source (without manually downloading them) in your pyenv using your openblas build:

          cd wcEcoli
          pip install numpy==1.14.5 scipy==1.0.1 --no-binary numpy,scipy

      Or combine this step with installing all the other pips by running:

          CVXOPT_BUILD_GLPK=1 pip install -r requirements.txt --no-binary numpy,scipy,cvxopt

      and if you already installed theano:

          theano-cache clear

   4. Check the installation

          python runscripts/debug/summarize_environment.py
          # It should include openblas_info with libraries 'openblas', the library_dirs as you
          # set, above, and define_macros with 'HAVE_CBLAS'.
          
          python
          import theano
          theano.config.blas.ldflags
          # This should look like '-L/opt/OpenBLAS/lib -lopenblas -lopenblas' with the library_dirs
          # as you set above.


## Setup Details

### pyenv tools

1. Install `pyenv`, `pyenv-virtualenv`, `pyenv-virtualenvwrapper`, and others, per the `requirements.txt` file. On Sherlock, these are already installed. Elsewhere, use your local package manager, e.g. brew on macOS.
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


## iTerm2 Tips including for Sherlock

iTerm2 is a macOS app that [greatly improves on the stock terminal app](https://www.iterm2.com/features.html).

Tips (also see [the FAQ](https://www.iterm2.com/faq.html)):

* If you configure it to save & load preferences to a Dropbox folder, you don't have to do much when switching to a new Mac.
* tmux Integration lets you make and adjust window split panes much more easily than typing tmux commands.
* [Shell Integration](https://www.iterm2.com/documentation-shell-integration.html) is very handy, but the regular setup didn't work quite right on Sherlock with the pyenv virtualenv shell prompt. So for Sherlock, Jerry just set up the Triggers as documented on that page. The "Prompt Detected" trigger is probably the most useful part since it lets you jump between shell prompts in the terminal output.

Example "Default" profile configuration for "Keys":
* Option up/down arrows: scroll one line up/down
* Shift left/right arrows: send hex code `0x02` or `0x06` (respectively) to move the cursor
* Control left/right arrows: Send `^[b` or `^[f` (respectively; `^[` is ESC) to move the cursor by words (assuming your `.inputrc` file uses EMACS style readline editing, which is the default)
* Option left/right arrows: Same as Control left/right arrows
* Command left/right arrows: send hex code `0x01` or `0x05` (respectively) to move the cursor to the start/end of line
* Left Option (alt) key: Esc+
* Right Option (alt) key: Normal

Example "Default" profile configuration for "Triggers":
* `@login.sherlock.stanford.edu's password:` --> Open Password Manager
* `Enter passphrase for key '/home/users/\w+/.ssh/id_rsa':` --> Open Password Manager
* `^\[(\w+)@(sh-[\w-]+) login! ([^\]]+)]\$ ` --> Prompt Detected
* ^ You can use the same regex for Report User & Host `\1@\2` and for Report Directory `\3`

Example overall configuration for "Keys":
* Control Tab, Control-Shift Tab: Next Tab, Previous Tab
* Shift up/down arrows: Scroll One Line Up/Down
* Command up/down arrow: Scroll to Top/End
* Control up/down arrows, Page Up/Down, Command Page Up/Down, Shift Page Up/Down: Scroll One Page Up/Down
* Command Home/End: Scroll to Top/End
