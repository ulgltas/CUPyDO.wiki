## Flow interface
The interface of Flow consists in a list of parameters defined as dictionary in a python function, and of a model gmsh geometry of mesh file.

```python
import os
def getParams():
    p = {}
    # Input/Output
    p['File'] = os.path.abspath(os.path.join(os.path.dirname(__file__), 'relative/path/to/.geo/or/.msh')) # Geometry or mesh file
    p['Pars'] = {'prm' : prm, '-opt' : opt, ...} # Parameters or options for model file
    p['Dim'] = double # Problem dimension (2 or 3)
    p['Format'] = string # Save format (vtk or gmsh)
    # Markers
    p['Fluid'] = string # Name of physical group containing the fluid
    p['Farfield'] = [string, ...] # LIST of name of physical groups containing the farfield boundaries (upstream/downstream should be first/last element)
    ## ... for 2D simulations
    p['Wing'] = string # Name of physical group containing the airfoil FSI boundary
    p['Wake'] = string # Name of physical group containing the wake
    p['Te'] =  string # Name of physical group containing the trailing edge
    ## ... or 3D simulations
    p['Wings'] = [string, ...] # LIST of names of physical group containing the lifting surface boundary
    p['Fsi'] = string # Name of the physical group containing the FSI boundary
    p['Fuselage'] = string # Name of the physical group containing the fuselage (non mandatory, can be omitted)
    p['Wakes'] = [string, ...] # LIST of names of physical groups containing the wake
    p['WakeTips'] = [string, ...] # LIST of names of physical groups containing the edge of the wake
    p['TeTips'] = [string, ...] # LIST of names of physical groups containing the edge of the wake and the trailing edge
    ## if simulation has a symmetry plane
    p['Symmetry'] = string # Name of physical group containing the (slip) symmetry boundary
    # Freestream flow
    p['M_inf'] = double # Freestream Mach number
    p['AoA'] = double # Freestream angle of attack
    p['AoS'] = double # Freestream angle of sideslip (can be omitted if zero)
    p['P_dyn'] = double # Freestream dynamic pressure
    # Geometry
    p['S_ref'] = double # Reference surface length (c_ref for 2D)
    p['c_ref'] = double # Reference chord length
    p['x_ref'] = double # Reference point for moment computation (x)
    p['y_ref'] = double # Reference point for moment computation (y)
    p['z_ref'] = double # Reference point for moment computation (z)
    # Numerical parameters
    p['LSolver'] = string # Linear solver (Pardiso, GMRES, MUMPS or SparseLU)
    p['NSolver'] = string # Nonlinear solver type (Picard or Newton)
    p['Rel_tol'] = double # Relative tolerance on solver residual
    p['Abs_tol'] = double # Absolute tolerance on solver residual
    p['Max_it'] = int # Solver maximum number of iterations
    p['M_crit'] = double # Critical Mach number above which density is damped
    ## Additional parameters for GMRES solver
    p['G_fill'] = double # Fill-in factor for ILU preconditioner
    p['G_tol'] = double # tolerance
    p['G_restart'] = double # number of restart
    ## Additional parameters for Newton solver...
    p['LS_tol'] = double # Tolerance on linesearch residual
    p['Max_it_LS'] = int # Linesearch maximum number of iterations
    p['AV_thrsh'] = double # Residual threshold below which the artificial viscosity is decreased
    ## ... or for Picard solver
    p['Relaxation'] = double # under-relaxation parameter
    return p
```