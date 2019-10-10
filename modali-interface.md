## Modali interface
The interface of modali consists in a list of parameters defined as dictionary in a python function, and in in a input files formatted as comma separated values (csv) containing the modes. Note that each line of this file contains the index of a node, its coordinates, and its considered mode(s) motion.

```python
import os
import numpy as np
def getParams():
    p = {}
    # Input file contining the modes
    p['File'] = os.path.abspath(os.path.join(os.path.dirname(__file__), 'relative/path/to/modes.csv'))
    # Modal matrices given as numpy array, must be of size mXm, where m is the number of modes
    p['M_q'] = np.diag([double, ...]) # mass matrix ()
    p['C_q'] = np.zeros((m, m), dtype=float) # damping matrix
    p['K_q'] = np.diag([double, ...]) # stiffness matrix
    # Initial conditions given as numpy array, must be of size mX1
    p['x_i'] = np.array([double, ...]) # initial modal displacements
    p['v_i'] = np.zeros(m, dtype=float) # initial modal velocities
    p['f_i'] = np.zeros(m, dtype=float) # initial modal loads
    # Number of modes (m)
    p['nm'] = p['x_i'].shape[0]
    # Extractors, given as python array, CANNOT BE EMPTY
    p['Extractors'] = [16, 13808] # global index of nodes to monitor
    return p
```