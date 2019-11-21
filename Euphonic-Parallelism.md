Euphonic will implement shared memory parallelism (SMP) on a single node, as it is planned that any more complex parallelism that is required (e.g. when generating entire S(Q, w) objects) will happen through Horace.

Due to Python's global interpreter lock which prevents multiple Python threads from performing computations simultaneously implementing SMP even on embarrassingly parallel problems isn't as simple as putting a directive around a for loop. However there are a few options for getting round this:

* Write the parallelisable parts in **C/C++ using OpenMP** directives and interface with Python (using CPython API, ctypes or PyBind11 for example). This could provide good performance improvements but implementing complex algorithms like the Ewald sum is nontrivial, and Euphonic would no longer be pure Python so not as easy to distribute.
* Use a library such as **Numba** to parallelise the most computationally expensive loops. This is easy to use, but doesn't support Numpy's Einsum, which Euphonic uses for a lot of it's calculations. After changing some loops to avoid using Einsum and parallelising them, I found I couldn't get a performance increase, possibly because Einsum is already highly optimised. Also, it doesn't really make sense to parallelise over small loops, when the entire problem is easily parallelisable over q-points.
* Use Python's built-in **multiprocessing** module, which spawns multiple Python processes which act as threads. This is easy to implement over the existing code and keeps Euphonic as pure Python. However, processes are relatively heavyweight and because of the way Multiprocessing works you have to implement some workarounds to get it to work with more complex OO code (e.g. Multiprocessing pickles objects to send them between processes, and by default methods bound to classes can't be pickled in Python 2. A small function is required to overwrite the default pickling to enable _calculate_phonons_at_q method bound to the InterpolationData class to be pickled)

### Implementation

I initially decided to implement parallelism using Python's multiprocessing module as it was quick and easy to implement, however I found it had a lot of limitations and the scaling wasn't great. For more details see [Euphonic Multiprocessing](Euphonic-Multiprocessing).

Due to the above issues with Python Multiprocessing I have instead started to investigate writing the loop over Q-points with C and OpenMP using the CPython API. For details see [Euphonic C Multithreading](Euphonic-C-Multithreading)
