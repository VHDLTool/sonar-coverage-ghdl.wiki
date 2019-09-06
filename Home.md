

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