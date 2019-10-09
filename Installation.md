Although CUPyDO is mainly written in Python, its light C++ core (ccupydo) has to be compiled and wrapped. The compilation itself is straightforward but requires some dependent external libraries to be correctly set up on your system.

### List of dependencies
* [Python](https://www.python.org/) - The main programming language and interpreter
* [CMake](https://cmake.org/) - Designed to build, test and package softwares
* [SWIG](http://www.swig.org/) - The wrapping tool
* MPI - Message Passing Interface - distribution such as [OpenMPI](https://www.open-mpi.org/) and its python bindings [mpi4py](http://pythonhosted.org/mpi4py/)
* [PETSc](https://www.mcs.anl.gov/petsc/) - Parallel scientific computations - and its python bindings [petsc4py](http://pythonhosted.org/petsc4py/)
