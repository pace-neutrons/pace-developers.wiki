[OClimax docs](https://sites.google.com/site/ornliceman/download)

# Running Oclimax

## File conversion
First any .phonon files must be converted to .oclimax, e.g.  
`oclimax convert -c La2Zr2O7.phonon -o`

## Single crystal calculation
For single crystal calculations, OClimax is run using `oclimax run La2Zr2O7-grid.oclimax La2Zr2O7.params La2Zr2O7.oclimax`, where `La2Zr2O7-grid.oclimax` contains the frequencies/eigenvectors on a grid over which to calculate the Debye-Waller factor, `La2Zr2O7.oclimax` contains freqs/eigenvecs for the q-points you want to plot, and `La2Zr2O7.params` contains the parameters for the calculation. A .params file can be generated using `oclimax run` with no other arguments. An example input parameter file is at `lzo/oclimax/011_scan/La2Zr2O7.params`. The values that must be set are:

**General Parameters**
* `TASK = 2` This must be set to 2 for single crystal S(Q,w) map calculations. Single crystal S(Q,Q) map calculations need TASK=3
* `INSTR = 3` Must be 3 for S(Q,w) or S(Q,Q) map calculations
* `TEMP = 100.00`
* `E_UNIT = 1` What energy unit to use (1 is meV)
* `OUTPUT = 0` Output format. I always just set it to standard.
* `MAXO = 1` Max order of excitation, doesn't matter as higher orders not implemented for single crystal
* `CONV = 2` What order to start convolution on, doesn't matter as not implemented for single crystal
* `PHASE = 1` **MUST BE SET TO 1 FOR CASTEP**, describes the phase factor convention
* `MASK = 0` Don't apply mask
* `ELASTIC = -1 -1` Parameters for the elastic line. It requires 2 values, we don't want to plot the elastic line so set both values as -1

**Energy Parameters**
* `MINE = 0.00` Energy bin minimum
* `MAXE = 98.4` Energy bin maximum. As far as I can see these are energy bin edges
* `dE = 0.9` Energy bin size
* `ECUT = 0.9` Excludes modes below this cutoff energy. This can help with comparison as it allows exclusion of acoustic modes near the gamma point, to avoid trying to compare where there is numerical instability.
* `ERES = -1` Energy resolution. Set to -1 as we don't want to apply a resolution function

**Q Parameters**  
The Q binning is calculated with **Q-axis = dot_product (Q_dir, Q_proj)/dot_product(Q_dir, Q_dir)**. `Q_dir` is defined in the Single Crystal Parameters section, and `Q_proj` is the list of q-points in the .phonon file. This can be used to define the Q-axis such that there is exactly 1 q-point in each bin, for comparison purposes. The following parameters define the Q-axis:
* `MINQ = 0.00` the left Q-bin edge
* `MAXQ = 10.01` the maximum Q-bin value
* `dQ = 0.02` the q-bin size
* `QRES = -1` Q-resolution. Set to -1 as we don't want to apply a resolution function 

**Instrument Parameters**  
The parameters in this section are used to calculate the instrumental resolution, or only apply if INSTR=1 or 2, so don't apply in this case. I'll list the parameter for completeness, but it actually doesn't matter what they are for our purposes:
* `THETA = 140.0 5.0`
* `Ef = 32.00`
* `Ei = 35.00`
* `L1 = 10.00`
* `L2 = 2.00`
* `L3 = 2.50`
* `dt_m = 3.91`
* `dt_ch = 5.95`
* `dL3 = 3.50`

**Single crystal parameters**  
These are the parameters which are used to calculate Q_dir in the equation in the Q parameters section. We have **Q_dir = HKL + 


## Other notes on running OClimax
### .params file
### Defining the Q-axis
Reminder: **Q-axis = dot_product (Q_dir, Q_proj)/dot_product(Q_dir, Q_dir)**  
This describes more in detail how to set the Q values so that there is one q-point in each bin. If, for example you have a set of q-points like:
```
-1.00  9.00  3.00
-1.00  8.95  2.95
-1.00  8.90  2.90
-1.00  8.85  2.85
...
-1.00 -0.95 -6.95
-1.00 -1.00 -7.00
```
First we have to find the offset (or origin), which is usually the first q-point. In this case we have `HKL= -1.0 9.0 3.0`. Now the origin has been recorded in the `HKL` parameter we can transform all the q-points:
```
-1.00  9.00  3.00
-1.00  8.95  2.95
-1.00  8.90  2.90
-1.00  8.85  2.85
...
-1.00 -0.95 -6.95
-1.00 -1.00 -7.00
```

The difference between one q-point and the next is `0.0 -0.05 -0.05`, so we have `Q_vec=0 -1 -1` as this is the direction the q-points are changing in. Our bin size should then be 0.05 so we have `dQ=0.05`. To determine our Q-axis minimum we have to apply the above formula to our first q-point:
`Q-axis = dot_product ((0, -1, -1), ())/dot_product(Q_dir, Q_dir)`
### Debye-Waller factor calculation

# OClimax output

# Comparing SimPhony and OClimax