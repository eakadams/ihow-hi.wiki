This wiki collects and explains the HI tutorials of the I-HOW workshop. 

The test dataset used throughout this tutorial is the D-configuration data of Sextans B from the [VLA ANGST sample](https://iopscience.iop.org/article/10.1088/0004-6256/144/4/123/pdf). VLA ANGST was a project to observe the HI content of all star-forming galaxies within 4 Mpc, where these galaxies were all also observed with HST as part of the ANGST legacy program. You can find more information on VLA ANGST on their [NRAO science website](https://science.nrao.edu/science/surveys/vla-angst/copy_of_the-little-things-survey).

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