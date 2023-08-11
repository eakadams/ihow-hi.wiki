## Inspection

After loading the data, the first step is to inspect and flag it. There are many ways to visualize and flag the data. `plotms` is the main visualization tool in CASA, and the data can be averaged and sliced in many different ways. This is covered in more detail in other tutorials with a few key examples below.

![Field inspection](https://github.com/eakadams/ihow-hi/blob/main/tutorial_images/field_inspection.jpg)

Plotting all data as a function of time (averaging all channels) and colorizing by field shows the two primary calibrator, phase, field, phase. Note the rising amplitudes for the source. Sextans B is a large source on the sky, and D-array has the shortes baselines, so this is likely field structure. Check this by plotting as a function of uvdistance:

![UV-distance inspection](https://github.com/eakadams/ihow-hi/blob/main/tutorial_images/uvdist_insp.jpg)
The large amplitudes are on short baselines, consistent with what expect.

This source is relatively strong, so also check for the ability to see the HI line in the uv data
![Channel inspection](https://github.com/eakadams/ihow-hi/blob/main/tutorial_images/chan_insp.jpg)
The line source is indeed clearly visible around channels ~130-140.
