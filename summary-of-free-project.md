* Verification
 * three outputs results, error [uncertainty], deriv have been verified comparing outputs.
 * results, deriv are correct
 * uncertainty is not correct - see [issue 45](https://github.com/UCL/gp_emulator/issues/45)
 * to be investigated. not sure if it is rounding errors or a bug. 
 * test_perband_emulator.py doesn't seem to be correct.
* Performance benchmark of predict function
 * benchmark.py - does it make sense?
 * speedup, emerald K80, legion M2070
 * memory copy 0.1%
* Truncate of input vectors
 * python part (34.2%)


next fortnight:





