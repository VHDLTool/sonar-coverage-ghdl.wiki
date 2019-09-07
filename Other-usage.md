## HTML report generation

## Install lcov and genhtml

sudo apt-get install lcov

## Run these command line into adder project base directory 

gcov -o adder.gcno adder.vhdl

lcov --directory . -c -o apport.info

genhtml -o ../rapport -t "couverture de code des tests" rapport.info

firefox ../rapport/index.html

![](https://github.com/Linty-Services/sonar-coverage-ghdl/blob/master/lcov-results.png)

## XML Cobertura gcovr report

## Install gcovr

sudo apt-get install gcovr

gcovr -r . --xml-pretty -o adder_tb.xml

![](https://github.com/Linty-Services/sonar-coverage-ghdl/blob/master/Cobertura-xml-report.png)