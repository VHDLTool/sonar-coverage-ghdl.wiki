## HTML report generation

## Install lcov and genhtml

sudo apt-get install lcov

## Run these command line from adder project base directory to generate HTML report

gcov -o adder.gcno adder.vhdl

lcov --directory . -c -o report.info

genhtml -o ../report -t "code coverage" report.info

firefox ../report/index.html

![](https://github.com/Linty-Services/sonar-coverage-ghdl/blob/master/lcov-results.png)

## XML Cobertura gcovr report

## Install gcovr

sudo apt-get install gcovr

## Run this command line from adder project base directory to generate HTML report

gcovr -r . --xml-pretty -o adder_tb.xml

![](https://github.com/Linty-Services/sonar-coverage-ghdl/blob/master/Cobertura-xml-report.png)