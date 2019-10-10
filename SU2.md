## SU2
https://su2code.github.io

### Linux
```bash
sudo apt-get install autoconf
git clone git@github.com:su2code/SU2.git
cd SU2
git checkout tags/v6.2.0
unset MKLROOT   # <= MKL should be disabled
./bootstrap
./configure --prefix=/path/to/SU2/install/folder CXXFLAGS="-O3" [--enable-mpi --with-cc=/path/to/mpicc --with-cxx=/path/to/mpicxx] --enable-PY_WRAPPER
make -j4
make install
```
Notes:
* The install step is mandatory!
* MPI should be enabled/disabled in both CUPyDO and SU2.
* If you use SU2 on a cluster using slurm, either mofify path/to/SU2/install/bin/SU2/run/interface.py to use `mpirun` instead of `srun` if slurm is detected, or define an environement variable `SU2_MPI_COMMAND="mpirun -n %i %s"`.
* If you use SU2 on a cluster, you might need to add `--disable-tecio` to the configure line.
