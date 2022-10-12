## DARTFlo
https://gitlab.uliege.be/am-dept/dartflo

### Linux
**Additional required packages**
```bash
sudo apt install libeigen3-dev # Eigen3
sudo apt install libtbb-dev # Intel TBB
```

**Additional optional recommended packages**
```bash
sudo apt install libmkl-dev && echo "export INCLUDE=${INCLUDE}:/usr/include/mkl" >> ~/.bashrc # Intel MKL
sudo apt install libvtk9-dev python3-vtk9 # VTK
```

**Compilation**
```bash
git clone https://gitlab.uliege.be/am-dept/dartflo
cd dartflo
mkdir build && cd build
cmake ..
make -j4
```