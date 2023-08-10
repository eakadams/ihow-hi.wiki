
## Retrieve data from the archive
To retrieve the raw data, go to the NRAO archive: [https://data.nrao.edu](https://data.nrao.edu). Enter `TDEM0025` in the "Project Code" field. This search returns a single program.  Expand that result by clicking the "+" icon. Select the only available dataset for download, and then click the download button. Select the `SDM-BDF dataset (all files)` option for download.

Follow the instructions in the NRAO emails for downloading the data once it is prepared. Generally, using the `wget` command is the most robust, and note that NRAO recommends wget2 for larger datasets.

## Load data into CASA
As this is JVLA data, we will need to use the task `importasdm`. Check the parameters of this task:
```
CASA <5>: inp importasdm                                                         
# importasdm -- Convert an ALMA Science Data Model observation into a CASA visibility file (MS)
asdm                     = ''                      # Name of input asdm directory (on disk)
vis                      = ''                      # Root name of the ms to be created. Note the .ms is NOT added
createmms                = False                   # Create a Multi-MS output
corr_mode                = 'all'                   # Specifies the correlation mode to be considered on input. A quoted
                                                   # string containing a sequence of ao, co, ac,or all separated by
                                                   # whitespaces is expected
srt                      = 'all'                   # Specifies the spectral resolution type to be considered on input. A
                                                   # quoted string containing a sequence of fr, ca, bw, or all separated
                                                   # by whitespaces is expected
time_sampling            = 'all'                   # Specifies the time sampling (INTEGRATION and/or SUBINTEGRATION) to be
                                                   # considered on input. A quoted string containing a sequence of i, si,
                                                   # or all separated by whitespaces is expected
ocorr_mode               = 'ca'                    # Output data for correlation mode AUTO_ONLY (ao) or CROSS_ONLY (co) or
                                                   # CROSS_AND_AUTO (ca)
compression              = False                   # Flag for turning on data compression
lazy                     = False                   # Make the MS DATA column read the ASDM Binary data directly (faster
                                                   # import, smaller MS)
asis                     = ''                      # Creates verbatim copies of the ASDMtables in the ouput measurement
                                                   # set. Value given must be a string of table names separated by spaces;
                                                   # A * wildcard is allowed.
wvr_corrected_data       = 'no'                    # Specifies which values are considerd in the SDM binary data to fill
                                                   # the DATA column in the MAIN table of the MS; yes for corrected, no
                                                   # for uncorrected, both for corrected and uncorrected (resulting in two
                                                   # MSs)
scans                    = ''                      # Processes only the specified scans. A scan specification consists of
                                                   # an exec block index followed by the : character, followed by a comma
                                                   # separated list of scan indexes or scan index ranges. (e.g.
                                                   # 0:1;1:2~6,8;2:,3:24~30)
ignore_time              = False                   # All the rows of the tables Feed, History, Pointing, Source, SysCal,
                                                   # CalDevice, SysPower, and Weather are processed independently of the
                                                   # time range of the selected exec block / scan.
process_syspower         = True                    # Process the SysPower table?
process_caldevice        = True                    # Process the CalDevice table?
process_pointing         = True                    # Process the Pointing table?
process_flags            = True                    # Create online flags in the FLAG_CMD sub-table?
   tbuff                 = 0.0                     # Time padding buffer (seconds)
   applyflags            = False                   # Apply the flags to the MS.
   savecmds              = False                   # Save flag commands to an ASCII file
   outfile               = ''                      # Name of ASCII file to save flag commands
flagbackup               = True                    # Back up flag column before applying flags.
verbose                  = False                   # Output lots of information while the filler is working
overwrite                = False                   # Over write an existing MS(s)
showversion              = False                   # Deprecated: Report the version of asdm2MS being used
useversion               = 'deprecated'            # Deprecated: Version of asdm2MS to be used (should work for all data)
bdfflags                 = False                   # Set the MS FLAG column according to the ASDM _binary_ flags
with_pointing_correction = False                   # Add (ASDM::Pointing::encoder - ASDM::Pointing::pointingDirection) to
                                                   # the value to be written in MS::Pointing::direction
convert_ephem2geo        = True                    # if True, convert any attached ephemerides to the GEO reference frame
                                                   # (time-spacing not changed)
polyephem_tabtimestep    = 0.0                     # Timestep (days) for the tabulation of polynomial ephemerides. A value
                                                   # <= 0 disables tabulation.
```

Follow the CASA guides tutorial to know which default parameters need to be changed. This is also in the [task documentation](https://casadocs.readthedocs.io/en/v6.5.1/api/tt/casatasks.data.importasdm.html). Note the documentation points out we will still have to do some flagging (shadowing and zero clipping) even though we are applying online flags.
```
importasdm(asdm='TDEM0025/observation.57965.96557349537/TDEM0025.sb34039638.eb34043648.57965.965492013886',
           vis='TDEM0025.ms',ocorr_mode='co',savecmds=True,outfile='TDEM0025_onlineflags.txt',applyflags=True)
```

Note there are errors about leap second tables. Leap second accuracy is not needed for the resolutions we are working at, but it is possible to update these tables.

Check the content of the dataset with `listobs`:
```
listobs(vis='TDEM0025.ms')
```
![Listobs output](https://github.com/eakadams/ihow-hi/blob/main/tutorial_images/listobs.jpg)
Note there are four fields observed: 1331+305 is 3C286, one of the primary flux calibrators. 1400+621 is a phase calibrator, and there are two targets: UGC8508 and DDO183. Also, the spectral window setup is complicated. This is the transition period up the VLA upgrade when the correlator had expanded frequency coverage but only in discrete chunks. 


Check the antenna layout:
```
plotants(vis='ao125_c_ugc8508.ms')
```
![Antenna layout](https://github.com/eakadams/ihow-hi/blob/main/tutorial_images/antenna_layout.jpg)

You can see this project was observed in the VLA -> JVLA transition based on the antenna naming scheme; those with an "E" had been upgraded and those with a "V" were classic.
