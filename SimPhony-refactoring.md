### Main changes after refactoring:
* Interpolation data is now a subclass of PhononData: this keeps vibrational and electronic data clearly separate
* Functions to reorder frequencies, calculate structure factor, sqw map are now class functions of PhononData, this has a few advantages:
    * Since InterpolationData is a subclass of PhononData, we can wrap InterpolationData’s version of these functions to do special things e.g. throw an error if a user tries to calculate the structure factor without having interpolated phonons first
    * Functions are easier to find using help()
    * Fewer imports are needed, instead of having to do:
    ```python
    from simphony.data.phonon import PhononData
    from simphony.calculate.scattering import structure_factor

    seedname = 'quartz'
    pdata = PhononData(seedname)
    scattering_lengths = {'O': 5.803, 'Si': 4.1491}
    sf = structure_factor(pdata, scattering_lengths)
    ```
    You can do:
    ```python
    from simphony.data.phonon import PhononData

    seedname = 'quartz'
    pdata = PhononData(seedname)
    scattering_lengths = {'O': 5.803, 'Si': 4.1491}
    sf = pdata.structure_factor(scattering_lengths)
    ```
* Better use of ‘private’ attributes: users don’t need to see mysterious variables like gvecs_cart, n_sc_images which relate to the internal Ewald sum and Fourier interpolation calculations
* Moved the code for reading .phonon/.castep_bin files out of the PhononData/InterpolationData classes into a separate _readers module to make it easier to add readers for different codes

### Classes before refactoring:

![](images/simphony-design/classes_simphony_old_private.png)

![](images/simphony-design/packages_simphony_old.png)

### Classes after refactoring:

![](images/simphony-design/classes_simphony_private.png)

![](images/simphony-design/packages_simphony.png)