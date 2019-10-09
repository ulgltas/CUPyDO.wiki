## Metafor
http://metafor.ltas.ulg.ac.be/dokuwiki/

### Linux
**Required packages**
```bash
sudo apt install subversion
sudo apt install bison flex 
mkdir Metafor && cd Metafor
git clone git@github.com:ulgltas/linuxbin.git
```
**Compilation**
```bash
svn co svn+ssh://username@blueberry.ltas.ulg.ac.be/home/metafor/SVN/oo_meta/trunk oo_meta
mkdir oo_metaB && cd oo_metaB
cmake -C ../oo_meta/CMake/configMachine-CUPyDO.cmake [-DCMAKE_INSTALL_PREFIX=/path/to/Metafor/install/folder] [-DCMAKE_BUILD_TYPE=Debug] ../oo_meta
make -j4
```
Notes: 
* Metafor cannot be built with the "parasolid" interface which uses the same class names as `waves/fwk`
* A "student" configuration can be used but some tests will not pass due to license restrictions.