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
## NIC4 (CÉCI cluster)
Build using GNU compilers, similar to the Linux one.

**Required packages**

NIC4 does not use aptitude. It is required to install `pip` beforehand. Make sure that the correct `pip` is being used!
```bash
module load gcc/4.9.2
module load python/2.7.10
module load cmake/3.5.2

export PATH="/home/ulg/nlcm/rboman/local/swig-3.0.11/bin":${PATH}
export LIB="/home/ulg/nlcm/rboman/local/pcre/lib":${LIB}
export INCLUDE="/home/ulg/nlcm/rboman/local/pcre/include":${INCLUDE}
export LD_LIBRARY_PATH="/home/ulg/nlcm/rboman/local/pcre/lib":${LD_LIBRARY_PATH}

pip2.7 install numpy scipy --user
```

**Optional packages for parallel build**
```bash
module load openmpi/1.6.4/gcc-4.9.2
pip2.7 install mpi4py --user
export PETSC_CONFIGURE_OPTIONS=--download-fblaslapack
pip2.7 install petsc --user
export PETSC_DIR=$HOME/.local/lib/python2.7/site-packages/petsc
pip2.7 install petsc4py --user
```

**Compilation**
```bash
mkdir build && cd build
[export INCLUDE=${INCLUDE}:$PETSC_DIR/include]
cmake [-DWITH_MPI=ON] [-DCMAKE_BUILD_TYPE=Debug] ..
make -j4
make install
```
Notes:
* `export INCLUDE=${INCLUDE}:$PETSC_DIR/include` will allow cmake to find PETSc.
* `-DWITH_MPI=ON` (default = OFF) will compile the parallel version of CUPyDO. This requires MPI and PETSc (and their respective Python bindings).
* `-DCMAKE_BUILD_TYPE=Debug` (default = Release) will compile a debug version of CUPyDO. The options -g -Wall and -Wextra are set to the compiler and will result in printing all the compilation warnings. Several debug messages are also printed on screen by CUPyDO during execution.
* The "install" step is mandatory. It copies the binaries in `CUPyDO/ccupydo`.

**Running**

Example SLURM script:
```bash
#!/bin/bash
#SBATCH --job-name=test_CPD
#SBATCH --output=log_CPD_test.txt
#
#SBATCH --ntasks=4
#SBATCH --nodes=1
#SBATCH --ntasks-per-node=4
#SBATCH --time=hh:mm:ss
#SBATCH --mem-per-cpu=1000
#
#SBATCH --mail-user=mail@example.com
#SBATCH --mail-type=all

module load python/2.7.10
module load openmpi/1.6.4/gcc-4.9.2

export SU2_RUN="$HOME/SU2/bin"
export PATH=$PATH:$SU2_RUN
export PYTHONPATH=$SU2_RUN:$PYTHONPATH

mpiexec -np 4 python run.py path/to/testfile_fsi.py
```
## Windows 10

## Mac OS X