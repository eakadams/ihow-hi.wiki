This wiki collects and explains the HI tutorials of the I-HOW workshop. 

The test dataset used throughout this tutorial is the D-configuration data of Sextans B from the [VLA ANGST sample](https://iopscience.iop.org/article/10.1088/0004-6256/144/4/123/pdf). VLA ANGST was a project to observe the HI content of all star-forming galaxies within 4 Mpc, where these galaxies were all also observed with HST as part of the ANGST legacy program. You can find more information on VLA ANGST on their [NRAO science website](https://science.nrao.edu/science/surveys/vla-angst/copy_of_the-little-things-survey).

We will use CASA for this, and the [CASA VLA Guides](https://casaguides.nrao.edu/index.php?title=Karl_G._Jansky_VLA_Tutorials) are a useful resource, in addition to the [CASA Docs](https://casadocs.readthedocs.io/en/stable/).

While this tutorial focuses on VLA HI data, MeerKAT follows the same principle, but with more baselines, and hence much larger datasizes.

The first steps of data retrieval, flagging and calibration are skipped during the HI portion of the workshop as they were covered earlier. You are welcome to also do these steps; you can start with "Load data into CASA" in the "Get the data" tutorial if you download the raw data from the tutorial google drive:
* [Get the data](https://github.com/eakadams/ihow-hi/wiki/Get-the-data)
* [Data inspection and flagging](https://github.com/eakadams/ihow-hi/wiki/Initial-data-inspection-and-flagging)
* [Cross calibration](https://github.com/eakadams/ihow-hi/wiki/Cross%E2%80%90calibration)

The steps that we will focus on during the workshop are:
* [Continuum subtraction](https://github.com/eakadams/ihow-hi/wiki/Continuum-subtraction)
* [Masking and cleaning](https://github.com/eakadams/ihow-hi/wiki/Masking-and-cleaning)
* [Moment map creation](https://github.com/eakadams/ihow-hi/wiki/Moment-maps)

You can find the data and other relevant files for the workshop at [this link](https://drive.google.com/drive/folders/1fRpLXBZkexacbAjyFys6Kkz-WzVI1qps?usp=sharing)