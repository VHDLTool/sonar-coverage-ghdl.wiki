## Ghdl installation

### _Installation of GCC sources. Sources are copied inside /usr/src/gcc‐7/_

sudo apt‐get install gcc‐7‐source

### _Extract GCC sources_

cd /usr/src/gcc‐7/
sudo tar xvf gcc‐7.4.0.tar.xz

### _Dependency for GCC_

sudo apt‐get install texinfo

cd /usr/src/gcc‐7/gcc‐7.4.0

### _Download in this folder isl-0.16.1.tar.bz2, mpc-1.0.3.tar.gz, mpfr-3.1.4.tar.bz2 and gmp-6.1.0.tar.bz2 from URL https://gcc.gnu.org/pub/gcc/infrastructure/_

./contrib/download_prerequisites

### _Download GHDL_

git clone "https://github.com/ghdl/ghdl.git" ghdl

### _Download GNAT (GHDL dependency)_

sudo apt‐get install gnat

### _Download zlib (GHDL dependency)_

sudo apt‐get install zlib1g‐dev

### _Configure GHDL_

cd ghdl
mkdir build
cd build
../configure ‐‐with‐gcc=/usr/src/gcc‐7/gcc‐7.3.0 ‐-prefix=/usr/local
sudo make copy‐sources
mkdir gcc‐objs
cd gcc‐objs

### _Configure GCC with this command line_

/usr/src/gcc‐7/gcc‐7.4.0/configure ‐‐prefix=/usr/local ‐‐enable‐
languages=c,vhdl ‐‐disable‐bootstrap ‐‐disable‐lto ‐‐
disable‐multilib ‐‐disable‐libssp ‐‐disable‐libgomp ‐‐disable‐libquadmath

### _Build GCC_

make ‐j2 && sudo make install

### _Build GHDL_

cd ..
make ghdllib
sudo make install

## Code analysis with coverage support

### Download Adder project from https://github.com/Linty-Services/adder

ghdl ‐a  ‐Wc,‐fprofile‐arcs ‐Wc,‐ftest‐coverage adder.vhdl

### Code analysis without coverage (for testbench for example)
ghdl ‐a  adder_tb.vhdl

### Code elaboration
ghdl ‐e ‐Wl,‐lgcov adder_tb

### Testbench run
ghdl ‐r adder_tb

### Generate coverage report
gcov ‐s ./ adder.vhdl

### Install VHDL-RC https://github.com/Linty-Services/VHDL-RC/wiki

### Build sonar-coverage-ghdl.jar plugin from this github repository

### Place the plugin into extension/plugins folder of VHDL-RC distribution

### Run the following command from adder project base directory to launch the analysis:
```console
rc-scanner
```