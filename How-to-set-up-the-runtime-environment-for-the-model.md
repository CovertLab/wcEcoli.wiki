# Create a pyenv

The [requirements.txt](https://github.com/CovertLab/wcEcoli/blob/master/requirements.txt) file contains terse setup instructions for a Python environment, mainly the package list to use with `pip install`. This page contains additional details.

* On Sherlock, see `$PI_HOME/downloads/` for notes on downloading and compiling native code packages like `glpk`, as needed to install new packages or new versions.
* See [Development-Tools](Development-Tools) for instructions to install the development tools including a C compiler, xcode, and pyenv.
* Use your package manager (e.g. **homebrew** on macOS) to install the needed packages [see the `requirements.txt` file for the current list], e.g.:

  ```bash
  brew install glpk openssl swig suite-sparse xz
  ```

## Setup mods to fix Non-determinism Issues, Jan. 8, 2019

**Problem:** Per [Issue #196](https://github.com/CovertLab/wcEcoli/issues/196), the Fitter does not always produce consistent results from run to run (serial or parallel). The following modifications to the setup instructions seem to fix that problem.

**Background:** You can install different implementations of BLAS (Basic Linear Algebra Subprograms) and link NumPy and SimPy to call them. OpenBLAS 0.3.5 fixes most of the problems with non-determinism and hanging.

   * Linux might come with an unoptimized version of BLAS.
   * MacOS comes with Apple's Accelerate. As of Dec. 5, 2018 OS 10.14.1 Mojave, it exhibits the Fitter non-determinism issues. See [#196](https://github.com/CovertLab/wcEcoli/issues/196).
   * Intel provides [Math Kernel Library (MKL) and related software](https://software.intel.com/en-us/articles/installing-the-intel-distribution-for-python-and-intel-performance-libraries-with-pip-and) optimized for their CPUs. It seems to run a little faster than Accelerate and OpenBLAS, and their `tbb` tool should fix the "oversubscription" problem where multiple processes collectively request too many CPU cores. **But** as of Dec. 5, 2018, it exhibits the Fitter non-determinism issues. Eventually it'll fix that and become a good choice for speed and easier installation.

      Installation steps [usable _after_ they fix the non-determinism bugs]:

          pip uninstall numpy scipy scikit-learn -y  # if you have these standard packages installed
          pip install intel-numpy intel-scipy tbb4py

   * OpenBLAS [release](https://github.com/xianyi/OpenBLAS/releases) `0.3.5` fixed several multi-threading bugs.

**Installation Steps:** For OpenBLAS, NumPy, and SciPy.

   1. Fetch OpenBLAS source, compile it, and install it in a local directory [It does not usually belong on the compiler include path and the linker library path] [On Sherlock, it's in `/home/groups/mcovert/downloads-sherlock2/compiled/openblas/lib`]:

          brew install gcc  # if you didn't have a gfortran compiler
          cd <the directory containing your git projects>
          git clone https://github.com/xianyi/OpenBLAS
          cd OpenBLAS
          git checkout v0.3.5
          make FC=gfortran
          sudo make PREFIX=/opt/OpenBLAS install  # pick another dir if you don't/can't sudo

   2. Download https://github.com/numpy/numpy/blob/master/site.cfg.example to your local file `~/.numpy-site.cfg`
   3. Uncomment and edit these openblas lines (_naming the directory you installed it into_) (or just save these lines; the rest of the downloaded `site.cfg` file is just instructions and commented-out configuration choices):

          [openblas]
          libraries = openblas
          library_dirs = /opt/OpenBLAS/lib
          include_dirs = /opt/OpenBLAS/include

   4. Install NumPy and SciPy from source (without manually downloading them) in your pyenv using your openblas build:

          cd wcEcoli
          pip install numpy==1.14.5 scipy==1.0.1 --no-binary numpy,scipy --force-reinstall

      Or combine this step with installing all the other pips by running:

          CVXOPT_BUILD_GLPK=1 pip install -r requirements.txt --no-binary numpy,scipy,cvxopt

      and if you already installed theano:

          theano-cache clear

   5. Check the installation

          python runscripts/debug/summarize_environment.py
          # It should include openblas_info with libraries 'openblas', the library_dirs as you
          # set, above, and define_macros with 'HAVE_CBLAS'.
          
          python
          import theano
          theano.config.blas.ldflags
          # This should look like '-L/opt/OpenBLAS/lib -lopenblas -lopenblas' with the library_dirs
          # as you set above.


## Create a pyenv

Note: When using pyenv and pip to install Python packages, note that some options may be needed like `PYTHON_CONFIGURE_OPTS="--enable-shared" pyenv install 2.7.15` and `CVXOPT_BUILD_GLPK=1 pip install -r requirements.txt --no-binary cvxopt`. It's not completely clear when to use them.

1. Install the relevant version of Python in pyenv if it's not already there, enabling shared (dynamic) libraries.

   Note: Before installing a new Python version on Sherlock, you might need to do [TODO: Should these be in module `wcEcoli/sherlock2`?]

```bash
    module load readline/7.0
    module load sqlite/3.18.0
```

or:

```bash
    export CPPFLAGS=-I/share/software/user/open/sqlite/3.18.0/include:/share/software/user/open/readline/7.0/include
```

to avoid

    WARNING: The Python readline extension was not compiled. Missing the GNU readline lib?
    WARNING: The Python sqlite3 extension was not compiled. Missing the SQLite3 lib?


```bash
  PYTHON_CONFIGURE_OPTS="--enable-shared" pyenv install 2.7.15
```

[If running the "small" unit tests (below) fails with an error that the loader can't load `.../pyenv/versions/.../lib/libpython2.7.a`, that means you didn't successfully enable the shared library.]

2. Create a pyenv and use it for the local directory.

```bash
  cd ~/wcEcoli  # or ~/dev/wcEcoli or wherever you cloned `wcEcoli` to
  pyenv local 2.7.15
  pyenv virtualenv wcEcoli2  # <-- picking a new virtualenv name
  pyenv local wcEcoli2
```

3. Upgrade the installers.

```bash
  pip install --upgrade pip setuptools virtualenv wheel
```

4. For Sherlock, see `$PI_HOME/installation_notes/scipy_with_openblas.txt` on how to build and install `scipy` from source using a site.cfg file. The example site.cfg might not be optimal.
   - NOTE: A plain `pip install` might now suffice for scipy.
   - TODO: Try using conda to install packages, esp. scipy, Intel MKL, and other binary packages. Also try the Intel Distribution for Python.

5. Then install all the other packages listed in `requirements.txt`:

```bash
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

6. Compile the project's native code.

```bash
  make clean compile
```

(Yes, that prints deprecation warnings.)

7. Run the unit tests.

```bash
  nosetests
```
