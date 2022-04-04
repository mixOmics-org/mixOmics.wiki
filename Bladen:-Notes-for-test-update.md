Things to test for:

* names of output ocmponents
* dimensions of output
* test full dataframes numerically (explore this a bit)
* test pass through of input parameters
* test type of output components
* test when certain errors should be raised

What functions do we test inadequately:

* `auroc`
  * only test for comp auroc values on one dataset
  * different parameters, different datasets, test for more values
* `background_predict`
  * only test one dataset and only test two numerical values. 
  * different parameters, different datasets, test for more values
* `circosPlot`
  * two datasets, only test that circos "works" (tests output is of matrix type)
  * check different parameter usage and wider range of numerical testing
* `diablo`
  * wide range of tests but only one dataset. small number of numerical values evaluated 
  * different parameters, another dataset


What functions do we test adequately (but could maybe still be improved):

* `cim`
  * tests for matricies, rcc, spca, spls (x2) and multilevel. two datasets. fairly sufficient for now
  * could maybe test with a variety of different parameters


What functions do we have no tests for:

*