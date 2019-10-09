## Waves/flow
https://github.com/ulgltas/waves

### Linux
**Required packages**
```bash
sudo apt-get install libgmm++-dev libeigen3-dev
sudo apt-get install libmumps-seq-dev libopenblas-dev
```
**Optionnal packages**
```bash
sudo apt-get install python-matplotlib
```
**Compilation**
```bash
git clone git@github.com:ulgltas/waves.git
cd waves
mkdir build && cd build
cmake -C disable-trilinos.cmake ..
make -j4
```