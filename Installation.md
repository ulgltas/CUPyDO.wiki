Although CUPyDO is mainly written in Python, its light C++ core (ccupydo) has to be compiled and wrapped. The compilation itself is straightforward but requires some dependent external libraries to be correctly set up on your system.

### List of dependencies
* [Python](https://www.python.org/) - The main programming language and interpreter
* [CMake](https://cmake.org/) - Designed to build, test and package softwares
* MPI - Message Passing Interface, distribution such as [OpenMPI](https://www.open-mpi.org/)
* [PETSc](https://www.mcs.anl.gov/petsc/) - Parallel scientific computations
* [SWIG](http://www.swig.org/) - The wrapping tool
* [mpi4py](http://pythonhosted.org/mpi4py/) - Python bindings for MPI
* [petsc4py](http://pythonhosted.org/petsc4py/) - Python bindings for PETSc