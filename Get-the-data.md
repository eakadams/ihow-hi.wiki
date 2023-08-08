
## Retrieve data from the archive
To retrieve the raw data, go to the NRAO archive: [https://data.nrao.edu](https://data.nrao.edu). Click "Show search inputs" and enter appropriate inputs for finding this data. First, use the "resolver" to enter the R.A. and Dec. for UGC8508 and use a small search radius of 15arcseconds. Select the telescope as both "VLA" and "EVLA" (this is before and after the major VLA upgrades). Select "L" as the receiver as HI observations are in L-band (this also means it is not necessary to specify a frequency). Finally, select "C" configuration as this configuration is the medium resolution of the B, C, and D observations.

After you search, you should see a result with the title "VLA and HST: Star Formation History and ISM Feedback in Nearby Galaxies"; this is the VLA ANGST program. Expand that result by clicking the "+" icon. Select the available dataset for download, and then click the download button. Make sure to click the box to "Return results as a tar file". This is good habit as it makes retrieval much easier for newer VLA data in MS format, but note that this dataset is classic VLA. Follow the instructions in the NRAO emails for downloading the data once it is prepared. Generally, using the `wget` command is the most robust and recommended.

## Load data into CASA
