**Warning: these are the old instructions to build a python script driving a CUPyDO computation from scratch. They are kept for reference, but may not longer be valid!**

This page gives a complete documentation for the user on how to use (instantiate) the different solvers and modules.

This can be done in a simple Python script, in which the import of CUPyDO has to be performed:

    import FSICoupler

## Solvers

The different solvers are instantiated and initialized (i.e. ready to iterate) through their respective interface, resulting in an object fluidSolver or solidSolver.

### SU2 (fluid)

    import SU2Interface
    fluidSolver = SU2Interface.SU2Solver(configFileName, nZone, nDim, computationType, nodalLoadsType, withMPI, comm)

* **configFileName** - the SU2 configuration file with extension (usually *.cfg)
* **nZone** - the number of SU2 zones (usually 1)
* **nDim** - the number of physical dimensions
* **computationType** - possible options are _steady_ for steady computation or _unsteady_ for unsteady computation
* **nodalLoadsType** - possible options are _pressure_ for SU2 to output pressures (N/m²) at interface node or _force_ to ouput forces (N)
* **withMPI** - possible options are _True_ for parallel computation or _False_ for serial computation
* **comm** - the MPI communicator in case of parallel run (_None_ (default) if serial)
    

### PFEM (fluid)

### Metafor (solid)

    import MtfInterface
    solidSolver = MtfInterface.MtfSolver(configFileName, computationType)

* **configFileName** - the Metafor data set file without extension (usually *.py)
* **computationType** - possible options are _steady_ for quasi-static computation or _unsteady_ for unsteady computation

**Advanced options**
* MtfSolver.saveAllFacs = (_bool_), conserve all the FACS from each time step if true

### GetDP (solid)

    import GetDPInterface
    solidSolver = GetDPInterface.GetDPSolver(configFileName, resolutionName, computationType, pyBindings)

* **configFileName** - the GetDP configuration file without extension (usually *.pro)
* **resolutionName** - the name of the resolution set in the configuration file
* **computationType** - possible options are _steady_ for static computation or _unsteady_ for unsteady computation
* **pyBindings** - possible options are _True_ or _False_, use the Python bindings of GetDP if true

### Rigid body integrator

    import RBMIntegratorInterface
    solidSolver = RBMIntegratorInterface.RBMIntegrator(configFileName, computationType)

* **configFileName** - the RBM integrator configuration file with extension (usually *.cfg)
* **computationType** - possible options are _steady_ for static computation or _unsteady_ for unsteady computation

## Manager

**Dependencies**: _fluidSolver_ and _solidSolver_

The manager is instantiated to create and store the MPI network of each partition of the solvers.

    manager = FSICoupler.Manager(fluidSolver, solidSolver, nDim, computationType='steady', comm=None)

* **fluidSolver** - fluid solver previously instantiated
* **solidSolver** - solid solver previously instantiated
* **nDim** - the number of physical dimensions
* **computationType** - possible options are _steady_ (default) for static computation or _unsteady_ for unsteady computation
* **comm** - the MPI communicator in case of parallel run (_None_ (default) if serial)

**Advanced options**
* manager.withFsi = (_bool_), turn off the mechanical transfer if false (default = _True_)
* manager.withCht = (_bool_), turn on the thermal transfer if true (default = _False_)

## Interpolator

**Dependencies**: _fluidSolver_, _solidSolver_ and _manager_

The interpolator is instantiated to map the interpolation (create interpolation matrices) between fluid-solid interface grids. Several interpolation types are available.

### Matching meshes mapping

Even if data interpolation is not required in case of matching meshes, an index mapping is still required.

    interpolator = FSICoupler.MatchingMeshesInterpolator(manager, fluidSolver, solidSolver, comm=None, chtTransferMethod='None', heatTransferCoeff=1.0)

* **manager** - manager previously instantiated
* **fluidSolver** - fluid solver previously instantiated
* **solidSolver** - solid solver previously instantiated
* **comm** - the MPI communicator in case of parallel run (_None_ (default) if serial)
* **chtTransferMethod** - possible options are _None_ (default), _hFTB_, _hFFB_, _FFTB_ or _TFFB_ depending on the choice of the thermal transfer method
* **heatTransferCoeff** - value (default = 1.0) of the numerical convective heat transfer coefficient for hFTB or hFFB.

### Conservative interpolator

Instantiate conservative interpolator based on CPC2 or TPS.

    interpolator = FSICoupler.RBFInterpolator(manager, fluidSolver, solidSolver, RBFradius=0.1, comm = None, chtTransferMethod=None, heatTransferCoeff=1.0)

CPC2:

* **manager** - manager previously instantiated
* **fluidSolver** - fluid solver previously instantiated
* **solidSolver** - solid solver previously instantiated
* **RBFradius** - value (default = 0.1) of the interpolation radius
* **comm** - the MPI communicator in case of parallel run (_None_ (default) if serial)
* **chtTransferMethod** - possible options are _None_ (default), _hFTB_, _hFFB_, _FFTB_ or _TFFB_ depending on the choice of the thermal transfer method
* **heatTransferCoeff** - value (default = 1.0) of the numerical convective heat transfer coefficient for hFTB or hFFB.

TPS:

    interpolator = FSICoupler.TPSInterpolator(manager, fluidSolver, solidSolver, comm = None, chtTransferMethod='None', heatTransferCoeff=1.0)

* **manager** - manager previously instantiated
* **fluidSolver** - fluid solver previously instantiated
* **solidSolver** - solid solver previously instantiated
* **comm** - the MPI communicator in case of parallel run (_None_ (default) if serial)
* **chtTransferMethod** - possible options are _None_ (default), _hFTB_, _hFFB_, _FFTB_ or _TFFB_ depending on the choice of the thermal transfer method
* **heatTransferCoeff** - value (default = 1.0) of the numerical convective heat transfer coefficient for hFTB or hFFB.

### Consistent interpolator

Instantiate consistent interpolator based on CPC2 or TPS.

CPC2:

    interpolator = FSICoupler.ConsistentRBFInterpolator(manager, fluidSolver, solidSolver, RBFradius=0.1, comm = None, chtTransferMethod='None', heatTransferCoeff=1.0)

* **manager** - manager previously instantiated
* **fluidSolver** - fluid solver previously instantiated
* **solidSolver** - solid solver previously instantiated
* **RBFradius** - value (default = 0.1) of the interpolation radius
* **comm** - the MPI communicator in case of parallel run (_None_ (default) if serial)
* **chtTransferMethod** - possible options are _None_ (default), _hFTB_, _hFFB_, _FFTB_ or _TFFB_ depending on the choice of the thermal transfer method
* **heatTransferCoeff** - value (default = 1.0) of the numerical convective heat transfer coefficient for hFTB or hFFB.

TPS:

    interpolator = FSICoupler.ConsistentTPSInterpolator(manager, fluidSolver, solidSolver, comm = None, chtTransferMethod='None', heatTransferCoeff=1.0)

* **manager** - manager previously instantiated
* **fluidSolver** - fluid solver previously instantiated
* **solidSolver** - solid solver previously instantiated
* **comm** - the MPI communicator in case of parallel run (_None_ (default) if serial)
* **chtTransferMethod** - possible options are _None_ (default), _hFTB_, _hFFB_, _FFTB_ or _TFFB_ depending on the choice of the thermal transfer method
* **heatTransferCoeff** - value (default = 1.0) of the numerical convective heat transfer coefficient for hFTB or hFFB.


## Criterion

**Dependencies**: None

The Criterion is instantiated in order to set the FSI convergence criterion. Only a norm-based criterion is available for now.

    criterion = FSICoupler.DispNormCriterion(fsiTolerance, chtTolerance=1e12)

* **fsiTolerance** - value for the convergence tolerance for the mechanical interaction
* **chtTolerance** - value for the convergence tolerance for the thermal interaction (default = 1e12)

## Algorithm

**Dependencies**: manager, fluidSolver, solidSolver, interpolator, criterion

The Algorithm is instantiated in order to set the coupling algorithm. Two main choices are available: relaxed block Gauss-Seidel (BGS) or Interface Quasi-Newton (IQN). After initialization, the coupled computation is simply launched with

    algorithm.run()

**Advanced options**
* Algorithm.writeInFSILoop = (_bool_), print information at each coupling iteration for each time step (unsteady computation, default = _False_) in the history file. _True_ by default for steady computation.

### Block Gauss-Seidel with static under-relaxation

    algorithm = FSICoupler.AlgorithmBGSStaticRelax(manager, fluidSolver, solidSolver, interpolator, criterion, nFSIIterMax, deltaT, timeTot, timeIterTreshold=-1, omega=1.0, comm=None)

* **manager** - manager previously instantiated
* **fluidSolver** - fluid solver previously instantiated
* **solidSolver** - solid solver previously instantiated
* **interpolator** - interpolator previously instantiated
* **criterion** - criterion previously instantiated
* **nFSIIterMax** - maximum number of coupling iterations (per time step if unsteady)
* **deltaT** - time step for unsteady computation (ignored when steady)
* **timeTot** - total simulated time (ignored when steady)
* **timeIterTreshold** - number of time iterations before starting the coupling (default = -1 for steady computation)
* **omega** - constant value of the relaxation parameter (default = 1.0)
* **comm** - the MPI communicator in case of parallel run (_None_ (default) if serial)

### Block Gauss-Seidel with Aitken's under-relaxation

    algorithm = FSICoupler.AlgorithmBGSAitkenRelax(manager, fluidSolver, solidSolver, interpolator, criterion, nFSIIterMax, deltaT, timeTot, timeIterTreshold=-1, omega=1.0, comm=None)

* **manager** - manager previously instantiated
* **fluidSolver** - fluid solver previously instantiated
* **solidSolver** - solid solver previously instantiated
* **interpolator** - interpolator previously instantiated
* **criterion** - criterion previously instantiated
* **nFSIIterMax** - maximum number of coupling iterations (per time step if unsteady)
* **deltaT** - time step for unsteady computation (ignored when steady)
* **timeTot** - total simulated time (ignored when steady)
* **timeIterTreshold** - number of time iterations before starting the coupling (default = -1 for steady computation)
* **omega** - minimum or maximum value for the relaxation parameter (default = 1.0)
* **comm** - the MPI communicator in case of parallel run (_None_ (default) if serial)

**Advenced options**
* AlgorithmBGSAitkenRelax.aitkenCrit = (_string_), possible values are _min_ or _max_ depending on the desired behavior when setting the relexation parameter at the beginning of each time step. The _min_ option will impose the minimum between the current value and _omega_, the _max_ option will impose the maximum between the current value and _omega_.

### Interface Quasi-Newton with Inverse Least Square (IQN-ILS)

    algorithm = FSICoupler.AlgorithmIQN_ILS(manager, fluidSolver, solidSolver, interpolator, criterion, nbFSIIterMax, deltaT, timeTot, timeIterTreshold=-1, omega=1.0, nbTimeToKeep=0, computeTangentMatrixBasedOnFirstIt = False, comm=None)

* **manager** - manager previously instantiated
* **fluidSolver** - fluid solver previously instantiated
* **solidSolver** - solid solver previously instantiated
* **interpolator** - interpolator previously instantiated
* **criterion** - criterion previously instantiated
* **nFSIIterMax** - maximum number of coupling iterations (per time step if unsteady)
* **deltaT** - time step for unsteady computation (ignored when steady)
* **timeTot** - total simulated time (ignored when steady)
* **timeIterTreshold** - number of time iterations before starting the coupling (default = -1 for steady computation)
* **omega** - minimum or maximum value for the relaxation parameter (default = 1.0)
* **nbTimeToKeep** - number of previous time steps (default = 0) that have to be used in the approximation of the tangent matrix
* **computeTangentMatrixBasedOnFirstIt** - possible options are _True_ or _False_, allows to build the tangent matrix of a given time step using differences with respect to the first FSI iteration instead of the previous iteration if _True_
* **comm** - the MPI communicator in case of parallel run (_None_ (default) if serial)

**Advenced options**
* AlgorithmIQN_ILS.useQR = (_bool_), uses QR decomposition as presented in Degroote _et al._ if true. Uses simple least square if false (not recommended, default = _True_)
* AlgorithmIQN_ILS.tollQR = (_float_), tolerance used for the QR decomposition (default = 1.0e-1)
* AlgorithmIQN_ILS.qrFilter = (_string_), type of QR filtering. Possible choices are _Degroote1_, _Degroote2_ and _Haelterman_ (default)