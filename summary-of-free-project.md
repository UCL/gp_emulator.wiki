* Performance benchmark of predict function
 * benchmark.py - does it make sense?
 * speedup, emerald K80, legion M2070
 * memory copy 0.1%
* Truncate of input vectors
 * python part (34.2%)
* Verification
 * three outputs: _result_, _error_ [uncertainty], _deriv_ are verified by comparing CPU and GPU outputs from test test_perband_emulator.py.
 * results, deriv are correct
 * uncertainty is not correct - see [issue 45](https://github.com/UCL/gp_emulator/issues/45)
    * to be investigated. not sure if it is rounding errors or a bug. 
 * [test_perband_emulator.py](https://github.com/UCL/gp_emulator/blob/master/tests/test_perband_emulator.py) input data is not correct. CPU results are wrong. 

Next:
* check the errors of uncertainty calculation.




