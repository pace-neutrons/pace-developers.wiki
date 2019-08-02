Note: Euphonic has just been refactored, for details see the [refactoring page](Euphonic-refactoring). To avoid confusion the following will refer to the refactored version.

## Classes <img align="right" src="images/euphonic-design/classes_euphonic_min.png">

All Euphonic objects are based on a main `Data` superclass, which contains any functions that can apply to both vibrational or electronic data e.g. DOS calculations. They are found in euphonic/data

`BandsData` - This is based on the Data class and contains electronic data, read from a CASTEP .bands file. Euphonic is able to read .bands data as it started development as a Python version of CASTEP's dispersion.pl and dos.pl scripts, which plot dispersion/dos for .phonon and .bands files.

`PhononData` - This is based on the Data class and contains vibrational data, read from a .phonon file. It has class methods to calculate the structure factor, S(Q,w) map and reorder frequency bands.

`InterpolationData` - This is a subclass of the PhononData class and contains the force constants matrix and any other required information from the .castep_bin file. It can calculate eigenvalues and eigenvectors at arbitrary q-points from the force constants matrix, and can use methods inherited from PhononData to then calculate the structure factor etc.

## Reading Data

The relevant file is read automatically when a Data object is created with a seedname argument, and optionally model and path keyword arguments. Any data read is stored as object attributes (see [docs](https://euphonic.readthedocs.io/en/5_refactor_classes/euphonic.data.interpolation.html#module-euphonic.data.interpolation))
```
from euphonic.data.interpolation import InterpolationData

seedname = 'graphite'
idata = InterpolationData(seedname, model='CASTEP', path='path/to/dir')
```

Currently, the readers for all CASTEP data (.phonon, .bands, .castep_bin) are in euphonic/_readers/_castep.py

## Calculating Data

All functions that calculate something are class functions of one of the above objects. e.g. to calculate the structure factor:
```
import numpy as np
from euphonic.data.phonon import PhononData

seedname = 'graphite'
pdata = PhononData(seedname)

# Structure factor
scattering_lengths = {'C': 6.646}
sf = pdata.calculate_structure_factor(scattering_lengths)

# S(Q,w) map
ebins = np.arange(0, 100, 1.0)
pdata.calculate_sqw_map(scattering_lengths, ebins, T=100)
```
The calculation functions always return the result. Some calculations also store the result in the object for use by other functions, see [docs](https://euphonic.readthedocs.io/en/5_refactor_classes/euphonic.data.phonon.html#euphonic.data.phonon.PhononData.calculate_sqw_map).
### Debye-Waller Factor
This is calculated if `calculate_structure_factor` or `calculate_sqw_map` is called with the `dw_arg` keyword argument. If it's a PhononData object, this can be a seedname of a .phonon file with a grid of points over which to calculate the DW factor. If an InterpolationData object, it can also be a length 3 list (e.g. [3,3,3]) specifying a Monkhorst-Pack grid over which to calculate the DW factor. 

### Phonon Interpolation
Interpolating phonons with an InterpolationData object is very simple, and options are set with keyword arguments (see [docs](https://euphonic.readthedocs.io/en/5_refactor_classes/euphonic.data.interpolation.html#euphonic.data.interpolation.InterpolationData.calculate_fine_phonons))
```
import numpy as np
from euphonic.data.interpolation import InterpolationData

idata = InterpolationData('quartz')

qpts = np.loadtxt('qpts.txt')
idata.calculate_fine_phonons(qpts, asr='reciprocal', dipole=True)
```
`calculate_fine_phonons` returns the eigenvalues and eigenvectors, and sets them as InterpolationData attributes. Currently  we don't have any functions to automatically generate a q-point list for the user. It's fairly simple to do with Numpy but maybe we should write some helper functions.

`InterpolationData` has quite a few functions and attributes to help with the interpolation, these are hidden from the user by prefixing an underscore e.g. `_calculate_supercell_images`, `_calculate_phases`. These don't show up when using `help(InterpolationData)`, but aren't truly private as they can still be seen by `dir()` by a determined user.

## Plotting
All plotting functions are in euphonic/plot, and return a figure object. This object can be manipulated to customise the figure and displayed ([docs](https://euphonic.readthedocs.io/en/5_refactor_classes/euphonic.plot.dispersion.html#module-euphonic.plot.dispersion))

```
from euphonic.data.phonon import PhononData
from euphonic.plot.dispersion import plot_dispersion

pdata = PhononData('graphite')
fig = plot_dispersion(pdata)
fig.show()
```
Currently the plotting functions are in their own module, rather than being class functions. I haven't decided if this is the best thing to do yet. There are also some functions in plot that probably should be made hidden.

## dispersion.py/dos.py scripts
These were originally developed to replicate the functionality of CASTEP's dispersion/dos.pl scripts, which read a .phonon/bands file and plot either a dispersion or DOS. They currently can't interpolate phonons, but this might be something that's useful, particularly for DOS. We need to decide what to do about these...

## Utility functions
There are various utility functions in euphonic/util.py e.g. calculating reciprocal lattice, determining if a point is equivalent to a gamma point. These functions can all be seen by the user, some might be useful to the user but it might be better to hide the others.

## Units
Units are handled by the Pint package (https://pint.readthedocs.io/en/0.9/). This turns every scalar or array with units into a 'Quantity' and is compatible with Numpy. This makes it easy to keep track of and convert units.

Each `Data` object has 2 functions `convert_e_units` and `convert_l_units` which will convert all applicable attributes of the object to the relevant energy or length units. By default energy units are in meV, so to convert to 1/cm you do `data.convert_e_units('1/cm')`, now all the freqs, ebins etc. attributes will be in 1/cm

## Tests
Unit tests are done using Python's unittest and set up to run on the Software Engineering Group's CI service ([Anvil](https://anvil.softeng-support.ac.uk/)) with both Python 2 and 3. However there are no integration tests or tests for the dispersion/dos.py scripts

## Parallelisation strategy
No parallelism is implemented currently, but it is proposed that at the moment shared memory parallelism would be sufficient for Euphonic, as anyone running Euphonic standalone would probably only want to do so for tens/hundreds of thousands of q-points and would probably run this on a single machine.

Computation of full S(Q,w) objects at millions/billions of q-points would be done through Horace which will handle distributed memory parallelism and would run an instance of Euphonic on each node.

## Use of symmetry
Currently Euphonic is dumb and makes no use of symmetry, it calculates for each q-point independently. We have to consider where this would fit in the code and how this could work with other codes (e.g. Greg's code)

Maybe Euphonic could have a 'lightweight' way of mapping points onto the IBZ which would suffice for calculations with tens of thousands of q-points, and the more complex logic of how to effectively sample the IBZ for linear interpolation should be in Horace or another external package.

## Future direction
### General development questions/direction
- Where should docs be kept? Github Wiki, readthedocs? Somewhere else?
- How are we approaching versioning/releases?
- Should plot functions be class functions?
- What to do about dispersion/dos.py scripts?

### New features/TODO?
- Investigate  parallelism
- Investigate use of symmetry
- Matlab wrappers for Euphonic
- Add S(Q,Q) plotting
- Add symmetrisation of dynamical matrix
- Add helper functions for creating q-point paths
- Add references/formulas to docs