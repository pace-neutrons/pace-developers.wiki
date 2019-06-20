Note: SimPhony has just been refactored, for details see the [refactoring page](SimPhony-refactoring). To avoid confusion the following will refer to the refactored version.

## Classes <img align="right" src="images/simphony-design/classes_simphony_min.png">

All SimPhony objects are based on a main `Data` superclass, which contains any functions that can apply to both vibrational or electronic data e.g. DOS calculations. They are found in simphony/data

`BandsData` - This is based on the Data class and contains electronic data, read from a CASTEP .bands file. SimPhony is able to read .bands data as it started development as a Python version of CASTEP's dispersion.pl and dos.pl scripts, which plot dispersion/dos for .phonon and .bands files.

`PhononData` - This is based on the Data class and contains vibrational data, read from a .phonon file. It has class methods to calculate the structure factor, S(Q,w) map and reorder frequency bands.

`InterpolationData` - This is a subclass of the InterpolationData class and contains the force constants matrix and any other required information from the .castep_bin file. It can calculate eigenvalues and eigenvectors at arbitrary q-points from the force constants matrix, and can use methods inherited from PhononData to then calculate the structure factor etc.

## Reading Data

The relevant file is read automatically when a Data object is created with a seedname argument, and optionally model and path keyword arguments. Any data read is stored as object attributes (see [docs](https://simphony-neutrons.readthedocs.io/en/5_refactor_classes/simphony.data.interpolation.html#module-simphony.data.interpolation))
```
from simphony.data.interpolation import InterpolationData

seedname = 'graphite'
idata = InterpolationData(seedname, model='CASTEP', path='path/to/dir')
```

Currently, the readers for all CASTEP data (.phonon, .bands, .castep_bin) are in simphony/_readers/_castep.py

## Calculating Data

All functions that calculate something are class functions of one of the above objects. e.g. to calculate the structure factor:
```
from simphony.data.phonon import PhononData

seedname = 'graphite'
pdata = PhononData(seedname)

# Structure factor
scattering_lengths = {'C': 6.646}
sf = pdata.calculate_structure_factor(scattering_lengths)

# S(Q,w) map
ebins = np.arange(0, 100, 1.0)
pdata.calculate_sqw_map(scattering_lengths, ebins, T=100)
```
The calculation functions always return the result. Some calculations also store the result in the object for use by other functions, see [docs](https://simphony-neutrons.readthedocs.io/en/5_refactor_classes/simphony.data.phonon.html#simphony.data.phonon.PhononData.calculate_sqw_map).
### Phonon Interpolation
Interpolating phonons with an InterpolationData object is very simple, and options are set with keyword arguments (see [docs](https://simphony-neutrons.readthedocs.io/en/5_refactor_classes/simphony.data.interpolation.html#simphony.data.interpolation.InterpolationData.calculate_fine_phonons))
```
from simphony.data.interpolation import InterpolationData

idata = InterpolationData('quartz')

qpts = np.loadtxt('qpts.txt')
idata.calculate_fine_phonons(qpts, asr='reciprocal', dipole=True)
```
`calculate_fine_phonons` returns the eigenvalues and eigenvectors, and sets them as InterpolationData attributes. Currently  we don't have any functions to automatically generate a q-point list for the user. It's fairly simple to do with Numpy but maybe we should write some helper functions.

`InterpolationData` has quite a few functions and attributes to help with the interpolation, these are hidden from the user by prefixing an underscore e.g. `_calculate_supercell_images`, `_calculate_phases`. These don't show up when using `help(InterpolationData)`, but aren't truly private as they can still be seen by `dir()` by a determined user.