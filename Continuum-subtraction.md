This part of the tutorial starts with a calibrated dataset of just the source: `sexb.ms`, and is the focus for the I-HOW workshop as the earlier steps are also part of the continuum imaging tutorial (cross-calibration is in common between line and continuum imaging).

## Make a first dirty image

It's useful to invert the dataset to make a first dirty cube to check the data quality and see where the source is.

In contrast to continuum imaging, we will use `specmode=cube` in the CASA `tclean` task. This provides optional new inputs setting the parameters of the cube. For now, we will use defaults, which is imaging each channel, but it is possible to regrid data spectrally when imaging.

Set `niter` to zero as we are making a dirty image to start.

```
tclean(vis='sexb.ms',imsize=300,cell='12arcsec',specmode='cube',niter=0,restfreq='1420.405752MHz',imagename='dirty')
```