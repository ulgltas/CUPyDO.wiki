This page will guide you through the installation of CUPyDO and its dependencies, both for serial and parallel build.

## Linux
Note that this build is using GNU compilers and OpenBlas.

**Required packages**
```bash
sudo apt-get install build-essential
sudo apt-get install cmake
sudo apt-get install python2.7 python2.7-dev libpython2.7-dev
sudo apt-get install swig
sudo apt-get install python-numpy python-scipy
```

**Optional packages for parallel build**
```bash
sudo apt-get install libopenblas-dev liblapack-dev
sudo apt-get install openmpi-bin openmpi-common libopenmpi-dev
sudo apt-get install petsc-dev
sudo apt-get install python-mpi4py
sudo apt-get install python-petsc4py
```

**Compilation**
```bash
mkdir build && cd build
[export INCLUDE=${INCLUDE}:/path/to/petsc/include]
cmake [-DWITH_MPI=ON] [-DCMAKE_BUILD_TYPE=Debug] ..
make -j4
make install
```
Notes:
* `export INCLUDE=${INCLUDE}:/path/to/petsc/include` will allow cmake to find PETSc. `path/to/petsc/include` is usually `/usr/lib/petscdir/version/` on Ubuntu/Debian using apt.
* `-DWITH_MPI=ON` (default = OFF) will compile the parallel version of CUPyDO. This requires MPI and PETSc (and their respective Python bindings).
* `-DCMAKE_BUILD_TYPE=Debug` (default = Release) will compile a debug version of CUPyDO. The options -g -Wall and -Wextra are set to the compiler and will result in printing all the compilation warnings. Several debug messages are also printed on screen by CUPyDO during execution.
* The "install" step is mandatory. It copies the binaries in `CUPyDO/ccupydo`.

**Testing**
```bash
ctest [-R include_pattern] [-E exclude_pattern] -j4
```

**Running**
Run test file (serial or parallel shared memory)
```bash
python run.py path/to/testfile_fsi.py -n4
```
or (parallel distributed memory)
```bash
mpirun -n4 python run.py path/to/testfile_fsi.py
```

## Windows 10

## Mac OS X