This page will guide you through the installation of CUPyDO and its dependices on Linux machines, both for serial and parallel build.

## Installation of dependencies

### CMake

CMake can be installed using the APT package manager:

    $ sudo apt-get install cmake

### Python (version 2.7)

Python 2.7 might be natively installed on your system. The command:

    $ python --version

should print something like:

    $ Python 2.7.X

If Python is not installed on your system, you can use the package manager:

    $ sudo apt-get install python2.7 python2.7-dev libpython2.7-dev

You might also install python-pip (for Python 2.7), which is a package manager dedicated to Python libraries:

    $ sudo apt-get install python-pip

Python modules such as numpy or scipy can be easily installed with pip:

    $ sudo pip install numpy scipy

### MPI and mpi4py (only for parallel build)

The OpenMPI package can be installed using the APT package manager:

    $ sudo apt-get install openmpi-bin openmpi-common libopenmpi-dev

and the Python bindings (mpi4py) can be installed using pip:

    $ sudo pip install mpi4py

The mpi4py package might be installed under /usr/local/lib/python2.7/dist-packages.

Note that MPI and mpi4py are not required for a serial build of CUPyDO.

### PETSc and petsc4py (only for parallel build)

PETSc could be installed using apt-get and the Python bindings using pip as for OpenMPI and mpi4py. However, we recommend using only pip to install petsc4py:

    $ sudo pip install petsc4py

as it will automatically resolve the dependencies and install the PETSc library in addition to the Python bindings. PETSc and petsc4py might be installed under /usr/local/lib/python2.7/dist-packages as well.

Note that PETSc and petsc4py are not required for a serial build of CUPyDO.

### SWIG

SWIG can be installed by using the APT package manager:

    $ sudo apt-get install swig

## Compilation of CUPyDO

We recommend to compile CUPyDO out of the sources. From the CUPyDO main directory, create and enter a new build folder:

    $ mkdir build
    $ cd build

Configure the compilation using CMake. For a default serial build:

    $ cmake ..

If all the dependencies are correctly set up on your system, the configuration should end without any error. Then simply use the command:

    $ make install

to build and install CUPyDO. All the libraries and the modules will be put in a _ccupydo_ directory.

### Other options for building CUPyDO

* **-DWITH_MPI=ON** (default = OFF) will compile the parallel version of CUPyDO. This requires MPI and PETSc (and their respective Python bindings)
* **-DCMAKE_BUILD_TYPE=Debug** (default = Release) will compile a debug version of CUPyDO. The options -g -Wall and -Wextra are set to the compiler and will result in printing all the compilation warnings. Several debug messages are also printed on screen by CUPyDO during execution.