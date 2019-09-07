Html report generation

Install lcov and genhtml

gcov -o adder.gcno adder.vhdl

lcov --directory . -c -o apport.info

genhtml -o ../rapport -t "couverture de code des tests" rapport.info

firefox ../rapport/index.html

![](https://github.com/Linty-Services/sonar-coverage-ghdl/blob/master/lcov-results.png)