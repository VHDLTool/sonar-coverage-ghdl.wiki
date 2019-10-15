## Getting coverage results

Download Adder project from https://github.com/Linty-Services/adder

### Code analysis with coverage support
ghdl ‐a  ‐Wc,‐fprofile‐arcs ‐Wc,‐ftest‐coverage adder.vhdl

### Code analysis without coverage (for testbench for example)
ghdl ‐a  adder_tb.vhdl

### Code elaboration
ghdl ‐e ‐Wl,‐lgcov adder_tb

### Testbench run
ghdl ‐r adder_tb

### Generate coverage report (statement coverage)
gcov ‐s ./ adder.vhdl

### Generate coverage report (condition coverage)
gcov -b ./ adder.vhdl

Coverage results will be stored into .gcov file. 

Use sonar-coverage-ghdl plugin to dashboard the results on Sonarqube.
For more information see [Run an analysis](https://github.com/Linty-Services/sonar-coverage-ghdl/wiki/Run-Analysis) or 
[Other usage, HTML, xml reports](https://github.com/Linty-Services/sonar-coverage-ghdl/wiki/Other-usage)



![](https://github.com/Linty-Services/sonar-coverage-ghdl/blob/master/Linty-adder-coverage.png)
