Go back: [[Horace framework redesign ideas]]

---

## A brief overview of Horace and Herbert

A scientific overview of Horace is given in the [Horace paper](https://www.sciencedirect.com/science/article/pii/S016890021630777X#s0015). 
"Horace" as described in the paper is actually split into two code-bases: `Horace` and `Herbert`.

This is partly a legacy issue, as `Herbert` descended from the older libraries [`libisis`](http://www.libisis.org/Main_Page) and `mgenie`.

`Herbert` contains:

- The [`sigvar`](https://github.com/pace-neutrons/Herbert/tree/master/utilities/classes/%40sigvar) class which encapsulates the data and its variance (standard error squared). 
This is used by all Horace and Herbert data classes (e.g. `dnd`, `sqw`, `IX_dataset_nd`) for arithmetic operations.
- It has its own data classes for n-D data, `IX_dataset_#d` where `#` is `1`, `2`, or `3`.
- Herbert handles all [plotting and graphics](https://github.com/pace-neutrons/Herbert/tree/master/graphics).
Importantly, Horace data objects such as `dnd` and `sqw` are converted into `IX_dataset_nd` just before plotting.
- Herbert contains the MultiFit class [`mfclass`](https://github.com/pace-neutrons/Herbert/tree/master/applications/multifit) which is used for fitting and modelling data.
- Herbert contains the prototype distributed computing framework implementation [`MPIFramework`](https://github.com/pace-neutrons/Herbert/tree/master/classes/MPIFramework)
- [The file loaders](https://github.com/pace-neutrons/Herbert/tree/master/classes/data_loaders) for several data formats, related to physical instruments. It also allows saving the data in some (e.g. NXSPE) instrument related formats.


`Horace` contains:

- The [`sqw`](https://github.com/pace-neutrons/Horace/tree/master/sqw) object which is the main data structure of the project.
- [Range of classes](https://github.com/pace-neutrons/Horace/tree/master/sqw/file_io) responsible for saving/loading sqw objects into memory also providing fast and efficient access to the data, which do not fit the memory. 
There are also methods, such as [`gen_sqw`](https://github.com/pace-neutrons/Horace/blob/master/algorithms/gen_sqw.m), to create an `sqw` object or file from multiple inelastic neutron scattering measurements, and [`cut_sqw`](https://github.com/pace-neutrons/Horace/blob/master/cut_sqw.m) to transform the data for plotting and fitting.
- The [`dnd`](https://github.com/pace-neutrons/Horace/tree/master/%40d3d) objects which are similar to `sqw` but do not have pixel (individual detector-energy counts from individual data runs) information, but just the rebinned data on a specified grid.
- Functions for resolution convolution using [`TobyFit`](https://github.com/pace-neutrons/Horace/tree/master/Tobyfit/Tobyfit).
- A [GUI](https://github.com/pace-neutrons/Horace/tree/master/GUI)
- An interface, [`disp2sqw`](https://github.com/pace-neutrons/Horace/blob/master/disp2sqw.m) for external codes to be used to evaluate a model on the coordinates of the data.
This is used by the [SpinW](https://github.com/SpinW/spinw/blob/master/swfiles/%40spinw/horace_sqw.m) interface.
A wrapper also allows this to be used by `multifit` / `TobyFit` as in this [SpinW example](http://spinw.org/SpinWAndHorace/#/fe_fit4)

---

Go back: [[Horace framework redesign ideas]]