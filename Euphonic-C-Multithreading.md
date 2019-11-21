I have made an initial implementation of calculating and diagonalising the dynamical matrix (no reciprocal ASR or dipole correction) using the CPython API and done some initial benchmarking for LZO for 50,000 q-points.

Comparison of total walltimes and speedup for the Python multiprocessing implementation and C API with OpenMP implementation:

![](images/euphonic-c/lzo_py_c.png)

![](images/euphonic-c/lzo_speedup_py_c.png)

The speedup shown isn't necessarily representative as this is total walltime, so includes the single threaded Python parts (e.g. file reading, initialisation of objects). I have use CProfile to get the time for just the C function that calculates and diagonalises the dynamical matrix:

![](images/euphonic-c/lzo_cprofile.png)

![](images/euphonic-c/lzo_cprofile_speedup.png)
