## Waves/flow
https://gitlab.uliege.be/am-dept/waves

### Linux
**Required packages**
```bash
sudo apt-get install libeigen3-dev
sudo apt-get install libopenblas-dev # or Intel MKL (see waves wiki)
```
**Optionnal packages**
```bash
sudo apt-get install python-matplotlib
sudo apt-get install libmumps-seq-dev
```
**Compilation**
```bash
git clone https://gitlab.uliege.be/am-dept/waves
cd waves
mkdir build && cd build
cmake -C disable-trilinos.cmake ..
make -j4
```