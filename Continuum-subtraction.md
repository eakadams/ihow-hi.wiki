This part of the tutorial starts with a calibrated dataset of just the source: `sexb.ms`, and is the focus for the I-HOW workshop as the earlier steps are also part of the continuum imaging tutorial (cross-calibration is in common between line and continuum imaging).

## Make a first dirty image

It's useful to invert the dataset to make a first dirty cube to check the data quality and see where the source is.

In contrast to continuum imaging, we will use `specmode=cube` in the CASA `tclean` task. This provides optional new inputs setting the parameters of the cube. For now, we will use defaults, which is imaging each channel, but it is possible to regrid data spectrally when imaging.

Set `niter` to zero as we are making a dirty image to start.

```
tclean(vis='sexb.ms',imsize=300,cell='12arcsec',specmode='cube',niter=0,restfreq='1420.405752MHz',imagename='dirty')
```

Display the cube in `imview` and play through the channels. What do you notice?

There is some structure in the noise. This can indicate that there is more flagging which needs to be done, but for now we will ignore it. It is also possible this is dirty beam response from unsubtracted continuum sources. The structure is also typical for natural weighting; we will change the weighting later.

You should be able to see at least one continuum source that shows up in individual channels, as in the channel below:
![Empty channel from dirty cube](https://github.com/eakadams/ihow-hi/blob/main/tutorial_images/dirty_empty_chan.jpg)
Note that it can be easier to see the continuum source by playing the movie as it stays in one place while the noise changes.
What are the approximate coordinates of the continuum source?

You should also be able to see the HI emission from Sextans B appear and disappear while playing through channels:
![Channel with line emission from dirty cube](https://github.com/eakadams/ihow-hi/blob/main/tutorial_images/dirty_line_chan.jpg)

Can you identify the channels that have source emission? Take the time to do that, as that information is needed for the next step and one of the reasons for making this first dirty cube.

You can use the spectral profiler to help identify channels, drawing a box approximately around the source:
![Spectral profile for dirty cube](https://github.com/eakadams/ihow-hi/blob/main/tutorial_images/spectral_profile.png)
The galaxy is approximately in channels ~85-150.


