SimPhony must be benchmarked both for performance and numerical accuracy against other codes. The chosen codes are [Ab2tds](http://ftp.esrf.fr/scisoft/AB2TDS/) and [OClimax](https://sites.google.com/site/ornliceman/download).

The main repository for storing benchmarking results is [here](https://bitbucket.org/RebeccaFair/simphony-benchmarking/src/master/)

## Ab2tds
### Preprocessing steps
Ab2tds has a few different steps to the calculation (BZ zone reconstruction, DW factor) and each needs specific parameters to match the SimPhony calculation:

**BZ Reconstruction**  
An example of this input can be found in `lzo/ab2tds/symmetry_input` in the repo. Docs [here](http://ftp.esrf.fr/scisoft/AB2TDS/zone_reconstruction.html)
* `APPLYTIMEREVERSAL = 0` Not sure whether this has an effect on the result
* `CALCULATECOMPLEMENT = 0` Don't know what this does
* `energy_scaling = 1.0`

**Debye-Waller factor**  
An example of this input can be found in `lzo/ab2tds/dw_input` in the repo. Docs [here](http://ftp.esrf.fr/scisoft/AB2TDS/debye_waller.html)
* `APPLYTIMEREVERSAL = 0` Not sure whether this has an effect on the result
* `Temperature = 100`

**Fourier Interpolation of Dynamical Matrix**  
An example of this input can be found in `lzo/ab2tds/fourier_input` in the repo. Docs [here](http://ftp.esrf.fr/scisoft/AB2TDS/dynamicalFT.html). This step might not be required if you're not using interpolation - need to test this.
* `APPLYTIMEREVERSAL = 0` Not sure whether this has an effect on the result
* `Nfour_interp = 4` This mostly depends on whether you're using Ab2tds to calculate structure factors with or without interpolation. If with interpolation I've found Nfour_interp = 4 on a CASTEP grid with phonon_fine_kpoint_mp_spacing = 0.005 works well for LZO 

### S(Q,w) map calculation
**Without Interpolation**  
This is run with the make_TDS_DispersionIntensityCurvesClone command. An example input parameter file 
 is at `lzo/ab2tds/fourier_input/011_scan/intensity_map_input.py`. This input file needs to match the specific cut you are simulating. Docs [here](http://ftp.esrf.fr/scisoft/AB2TDS/DispersionIntensityCurvesClone.html)
* `APPLYTIMEREVERSAL = 0` Not sure whether this has an effect on the result
* `Temperature = 100`
* `resolutionfile='resolution.txt'` A file with 2 columns; the energy in cm-1 and the value of the resolution function. For benchmarking purposes, we don't want to apply a resolution function at all as that's not what we're testing. To try an convolve with a delta function I tried:  
```-4  0.000000e+00
-3  0.000000e+00
-2  0.000000e+00
-1  0.000000e+00
 0  1.000000e+00
 1  0.000000e+00
 2  0.000000e+00
 3  0.000000e+00
 4  0.000000e+00
 5  0.000000e+00
```