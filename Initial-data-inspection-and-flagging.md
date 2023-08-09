## Inspection

After loading the data, the first step is to inspect and flag it. There are many ways to visualize and flag the data. `plotms` is the main visualization tool in CASA, and the data can be averaged and sliced in many different ways. This is covered in more detail in other tutorials with a few key examples below.

![Field inspection](https://github.com/eakadams/ihow-hi/blob/main/tutorial_images/field_inspection.jpg)
Plotting all data as a function of time and colorizing by field shows the two target observations, use the locator to confirm UGC8508 is the first one (orange).

The spectral window setup was odd, so next visualize that. UGC8508 has a recessional velocity of around ~60 km/s, so can identify the most appropriate spectral window. But there doesn't actually seem to be a great one?