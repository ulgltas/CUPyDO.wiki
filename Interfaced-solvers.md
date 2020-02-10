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
* [[Metafor]] - http://metafor.ltas.ulg.ac.be/dokuwiki/ - revision 3435
* [[RBM]] - https://github.com/ulgltas/NativeSolid - [v1.0](https://github.com/ulgltas/NativeSolid/releases/tag/v1.0)
* [[modali]] - https://github.com/ulgltas/modali - [v1.0.1](https://github.com/ulgltas/modali/releases/tag/v1.0.1)
* [[GetDP]] - http://getdp.info/
* [[SU2]] - https://su2code.github.io/ - [v6.2.0](https://github.com/su2code/SU2/releases/tag/v6.2.0)
* [[Flow]] - https://gitlab.uliege.be/am-dept/waves - [flow-v1.5 or v1.5](https://gitlab.uliege.be/am-dept/waves/-/releases)
* [[PFEM]] - https://gitlab.uliege.be/am-dept/PFEM - [v1.1](https://gitlab.uliege.be/am-dept/PFEM/tags/v1.1)
* [[VLM]] - https://github.com/ulgltas/VLM - [v1.0.0](https://github.com/ulgltas/VLM/releases/tag/v1.0.0)