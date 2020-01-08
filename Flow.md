## Waves/flow
https://gitlab.uliege.be/am-dept/waves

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
git clone https://gitlab.uliege.be/am-dept/waves
cd waves
mkdir build && cd build
cmake -C disable-trilinos.cmake ..
make -j4
```