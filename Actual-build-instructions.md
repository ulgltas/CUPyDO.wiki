**This is a copy-paste of the updated build instructions previously contained in readme. It has to be reworked and sorted!**

## CUPyDO Compilation (linux - gcc)
Required packages
```bash
sudo apt-get install build-essential
sudo apt-get install cmake
sudo apt-get install python2.7 python2.7-dev libpython2.7-dev
sudo apt-get install swig
sudo apt-get install python-numpy python-scipy
```
Optional packages (parallel build, required for SU2+MPI)
```bash
sudo apt-get install libopenblas-dev liblapack-dev
sudo apt-get install openmpi-bin openmpi-common libopenmpi-dev
sudo apt-get install petsc-dev
sudo apt-get install python-mpi4py
sudo apt-get install python-petsc4py
```
Compilation
```bash
mkdir build && cd build
[export INCLUDE=${INCLUDE}:/path/to/petsc/include]
cmake [-DWITH_MPI=ON] [-DCMAKE_BUILD_TYPE=Debug] ..
make -j4
make install
```
Notes:
* MPI should be enabled if you want to use the MPI version of SU2. Keep this option disabled otherwise. 
* `path/to/petsc/include` is usually `/usr/lib/petscdir/version/` on Ubuntu/Debian
* The "install" step is mandatory. It copies the binaries in `CUPyDO/ccupydo`.


Run test battery
```bash
ctest [-R include_pattern] [-E exclude_pattern] -j4
```

Run test file (serial or parallel shared memory)
```bash
python run.py path/to/testfile_fsi.py -n4
```
or (parallel distributed memory)
```bash
mpirun -n4 python run.py path/to/testfile_fsi.py
```

## Interfaced solvers compilation (linux - gcc)
Brief instructions to compile interfaced solvers. The full documentation is available on the aforementioned websites.
The directories containing the external solvers must be placed at the same level as CUPyDO directory.

### Common packages
```bash
sudo apt-get install gmsh
sudo apt-get install libtbb-dev
sudo apt-get install libvtk6.3 libvtk6-dev libvtk6-qt-dev python-vtk6 python-pyqt5
```

### Metafor
[Linux, Windows, macOS]

Required packages
```bash
sudo apt install subversion
sudo apt install bison flex 
mkdir Metafor && cd Metafor
git clone git@github.com:ulgltas/linuxbin.git
```
Compilation
```bash
svn co svn+ssh://username@blueberry.ltas.ulg.ac.be/home/metafor/SVN/oo_meta/trunk oo_meta
mkdir oo_metaB && cd oo_metaB
cmake -C ../oo_meta/CMake/configMachine-CUPyDO.cmake [-DCMAKE_INSTALL_PREFIX=/path/to/Metafor/install/folder] [-DCMAKE_BUILD_TYPE=Debug] ../oo_meta
make -j4
```
Notes: 
* Metafor cannot be built with the "parasolid" interface which uses the same class names as `waves/fwk`
* A "sutdent" configuration can be used but some tests will not pass due to license restrictions.

### RBM [NativeSolid]
[Linux]

Required packages
```bash
sudo apt-get install liblapacke-dev
sudo apt-get install libatlas-base-dev
```
Compilation
```bash
git clone git@github.com:ulgltas/NativeSolid.git
cd NativeSolid
mkdir build && cd build
cmake ..
make -j4
```
Windows: FIX LAPACKE

### modali
[Linux]

Get the code
```bash
git clone git@github.com:ulgltas/modali.git
```

### SU2
[Linux]
```bash
sudo apt-get install autoconf
git clone git@github.com:su2code/SU2.git
cd SU2
git checkout tags/v6.2.0
unset MKLROOT   # <= MKL should be disabled
./bootstrap
./configure --prefix=/path/to/SU2/install/folder CXXFLAGS="-O3" [--enable-mpi --with-cc=/path/to/mpicc --with-cxx=/path/to/mpicxx] --enable-PY_WRAPPER [--enable-tecio]
make -j4
make install
```
Notes:
* The INSTALL step is mandatory!
* MPI should be enabled/disabled in both CUPyDO and SU2.
* If you use SU2 on a cluster using slurm, either mofify path/to/SU2/install/bin/SU2/run/interface.py to use `mpirun` instead of `srun` if slurm is detected, or define an environement variable `SU2_MPI_COMMAND="mpirun -n %i %s"`.


### Waves/flow
[Linux, Windows, macOS]

Required packages
```bash
sudo apt-get install libgmm++-dev libeigen3-dev
sudo apt-get install libmumps-seq-dev libopenblas-dev
```
Optionnal packages
```bash
sudo apt-get install python-matplotlib
```
Compilation
```bash
git clone git@github.com:ulgltas/waves.git
cd waves
mkdir build && cd build
cmake -C disable-trilinos.cmake ..
make -j4
```
Note:
* `disable-trilinos.cmake` is not mandatory but it helps save much build time.

### PFEM
[Linux, Windows, macOS]
```bash
git clone git@github.com:ulgltas/waves.git 
[build waves as above]
git@gitlab.uliege.be:am-dept/PFEM.git
cd PFEM
mkdir build && cd build
cmake ..
make -j4
```