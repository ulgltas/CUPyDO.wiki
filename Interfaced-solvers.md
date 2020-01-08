## Interfaced solvers compilation
This page gives brief instructions to compile interfaced solvers. The full documentation is available on the dedicated solver websites.
Note that the directories containing the external solvers must be placed at the same level as CUPyDO directory.

### Common packages
Several interfaced solvers will need the following packages: gmsh, TBB and VTK. On linux, they can be obtained with
```bash
sudo apt-get install gmsh
sudo apt-get install libtbb-dev
sudo apt-get install libvtk6.3 libvtk6-dev libvtk6-qt-dev python-vtk6 python-pyqt5
```

### Solver list
* [[Metafor]] - http://metafor.ltas.ulg.ac.be/dokuwiki/
* [[RBM]] - https://github.com/ulgltas/NativeSolid
* [[modali]] - https://github.com/ulgltas/modali
* [[GetDP]] - http://getdp.info/
* [[SU2]] - https://su2code.github.io/
* [[Flow]] - https://gitlab.uliege.be/am-dept/waves
* [[PFEM]] - https://gitlab.uliege.be/am-dept/PFEM
* [[VLM]] - https://github.com/ulgltas/VLM