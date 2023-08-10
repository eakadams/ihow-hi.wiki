This wiki collects and explains the HI tutorials of the I-HOW workshop. 

The test dataset used throughout this tutorial is the same used in the [CASA guides VLA HI tutorial](https://casaguides.nrao.edu/index.php/HI_21cm_(1.4_GHz)_spectral_line_data_reduction:_LEDA_44055-CASA6.5.2). Thus, that tutorial can be used to supplement the information here.

We will use CASA for this, and the [CASA VLA Guides](https://casaguides.nrao.edu/index.php?title=Karl_G._Jansky_VLA_Tutorials) are a useful resource, in addition to the [CASA Docs](https://casadocs.readthedocs.io/en/stable/).

While this tutorial focuses on VLA HI data, MeerKAT follows the same principle, but with more baselines, and hence much larger datasizes.

The steps of calibration and imaging are:
* Get the data
* Initial data inspection and flagging
* Setup the model for the flux calibrator
* Delay calibration
* Bandpass calibration
* Gain calibration
* Set the flux scale
* Apply the solutions
* Inspect corrected data
* Split data
--------------------------
* Continuum subtraction
* ......

Note that the HI tutorials in the I-HOW workshop focus on the continuum subtraction and later steps. The previous steps are recorded for informational purposes but are also covered in the continuum tutorial.