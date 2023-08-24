Now that we have continuum-subtracted data, it's time to properly image the data. In order to do so, we need to clean the real emission. Generally, we want to clean deeply where there is emission, as this is important for getting the flux right (making sure everything is in clean beam units, rather than a mix of clean beam and dirty beam). But we don't want to clean where there isn't source emission, as that impacts the noise properties (and can be computationally intensive).

Another important note is that with a bright source, like we have here, we initially see emission that is also in the sidelobes, so we have to be careful and iteratively build a mask, only cleaning where we are sure there is real emission.
![Strong line channel from continuum subtracted dirty cube](https://github.com/eakadams/ihow-hi/blob/main/tutorial_images/dirty_strong_line_chan.jpg)

## First mask

As we start with building the mask and final cleaned cube, we want to first start with a dirty cube with our final imaging specifications. Choosing the weighting that will be used for creating final data products depends on the science case. The default is `natural` weighting which nominally has the best sensitivity but the worst spatial resolution. In addition, the PSF has strong lobes, meaning there is a large difference between the clean and dirty beams, which is best avoided.  We will use a Briggs weighting with robust=0.2. This is generally a reasonable compromise between the extremes of uniform and natural weighting.

```
tclean(vis='sexb.ms.contsub',imsize=300,cell='10arcsec',specmode='cube',niter=0,restfreq='1420.405752MHz',imagename='dirty_rob',
weighting='briggs',robust=0.2,outframe='bary')
```

To build the first stage mask, find a clip that contains only real emission, and not sidelobes. Do this by plotting contours in the CASA viewer. What level do you find that contains only real emission?

A clip of 0.075 will only include real emission (located at the center of image, not in the sidelobes on the side). There will also be channels that are not yet cleaned with this clip, but we will get to them. Create a mask with this clip:
```
immath(imagename='dirty_rob.image',mode='evalexpr',expr='iif(IM0>0.075,1,0)',outfile='mask1.im')
```
We are basically creating a new image that is 1 above the clip level and 0 below it. This is because this is the format CASA expects for an image mask in the `tclean` task: 1 where the data should be cleaned, and 0 where it shouldn't.

Load the mask into the viewer to confirm the clip is good.

Create a clean image using this mask. Within that mask, clean to 10% the level of the clip. By setting a threshold for cleaning, we can set the `niter` value (number of iterations) very high, knowing that we will stop at a reasonable threshold.
```
tclean(vis='sexb.ms.contsub',imsize=300,cell='10arcsec',specmode='cube',restfreq='1420.405752MHz',imagename='clean1',
weighting='briggs',robust=0.2,niter=100000,threshold='7.5mJy',mask='mask1.im')
```

## Second mask

Now we want to expand our clean mask, by using this new, partially-cleaned image, to find a deeper clip that will include only real emission. Again, use the viewer to find a clip. What level do you find?

A clip of 0.06 will only include real emission and extend our mask, including channels that weren't previously cleaned. We still aren't getting quite all the channels, but we are getting there. Create a mask with this clip:
```
immath(imagename='clean1.image',mode='evalexpr',expr='iif(IM0>0.06,1,0)',outfile='mask2.im')
```

Load the mask into the viewer to confirm the clip is good.

Create a clean image using this mask. Within that mask, clean to 10% the level of the clip. We could actually resume cleaning our previous image; however this is a small dataset and conceptually it's easier to separate things out, so that is what we will do. 
```
tclean(vis='sexb.ms.contsub',imsize=300,cell='10arcsec',specmode='cube',restfreq='1420.405752MHz',imagename='clean2',
weighting='briggs',robust=0.2,niter=100000,threshold='6.0mJy',mask='mask2.im')
```

## Third mask

Use the newly cleaned image to again expand the clean mask. What clip level do you find when exploring `clean2.image`?

A clip of 0.045 will only include real emission and extend our mask, including channels that weren't previously cleaned. We still aren't getting quite all the channels, but we are very close - the channels that aren't in the mask are very close to the noise. Create a mask with this clip:
```
immath(imagename='clean2.image',mode='evalexpr',expr='iif(IM0>0.045,1,0)',outfile='mask3.im')
```

Load the mask into the viewer to confirm the clip is good.

Create a clean image using this mask. Within that mask, clean to 10% the level of the clip. We could actually resume cleaning our previous image; however this is a small dataset and conceptually it's easier to separate things out, so that is what we will do. 
```
tclean(vis='sexb.ms.contsub',imsize=300,cell='10arcsec',specmode='cube',restfreq='1420.405752MHz',imagename='clean3',
weighting='briggs',robust=0.2,niter=100000,threshold='4.5mJy',mask='mask3.im')
```

## Fourth mask

Now as we build to the final mask, we will smooth the image to help identify real emission. In particular, it is important to find emission that is on the level of the noise and clean it.  

First, get the beam size for the image using `imhead`:
```
imhead(imagename='clean3.image')
```
Looking at the output, the beam size is ~46"x43". We want to smooth to ~2x the beam size, so we will aim for 90".
```
imsmooth(imagename='clean3.image',kernel='gauss',targetres=True,major='90arcsec',minor='90arcsec',pa='0deg',outfile='smooth_clean3.image')
```

We will now clip on this image to create a mask. We can see channels where the lack of cleaning clearly impacts things (very linear structure), so we will stick with a manual clip at this point. What level can you clip at?

A clip of 0.08 will only include real emission and extend our mask. Create a mask with this clip:
```
immath(imagename='smooth_clean3.image',mode='evalexpr',expr='iif(IM0>0.08,1,0)',outfile='mask4.im')
```

Load the mask into the viewer to confirm the clip is good. There is one small blip that comes in, but we will ignore it for now and instead ensure that it is not in our final mask.

Create a clean image using this mask. We need to set a level for the original data, at a different resolution. Now is a good time to check the noise of that (in a line-free channel/s) so that we can clean to a fraction of the noise (generally 0.5rms).
```
imstat(imagename='clean3.image',chans='5~25')
```

The noise is 7.4 mJy/beam, so clean to half that level
```
tclean(vis='sexb.ms.contsub',imsize=300,cell='10arcsec',specmode='cube',restfreq='1420.405752MHz',imagename='clean4',
weighting='briggs',robust=0.2,niter=100000,threshold='3.7mJy',mask='mask4.im')
```

## Final Mask
We have now cleaned emission is most channels, so we can move to our final mask. When making the final mask, a quantitative approach is to clip at a given value of the noise and then manually select emission that is part of the source (as any reasonable clip will also include some noise). We will again do this on a smoothed image, as it allows us to identify/include emission at the edge of the galaxy.

```
imsmooth(imagename='clean4.image',kernel='gauss',targetres=True,major='90arcsec',minor='90arcsec',pa='0deg',outfile='smooth_clean4.image')
```
```
imstat(imagename='smooth_clean4.image',chans='5~25')
```
The noise is 9.8mJy/beam. We will clip at 3sigma, 29.4 mJy/beam. Look at the 3- and 4-sigma levels in the viewer, and note that emission is in channels ~87-147.

Clip to get the mask, but this also includes noise:
```
immath(imagename='smooth_clean4.image',mode='evalexpr',expr='iif(IM0>0.0294,1,0)',outfile='tmp_mask5.im')
```

Now we need to select only the real emisison. Below is a tested example of how to do this in casa 4.5.1, with further options described in a section below. If there is not time to edit the cleanmask yourself, you may also use the cleanmask in the tutorial drive with the following commands:
```
```

Now open up a tool to interactively select regions of real emission. Unfortunately, the `drawmask` tool (e.g., https://casaguides.nrao.edu/index.php/Masking_images_for_analysis) doesn't seem to be working. We will use an interactive clean as a work-around to this, but generally I find it better to separate the mask creation from cleaning for ease of tracking things. I also find it easier to select regions with emission (the drawmask approach), rather than deleting spurious regions, which is what we will do here.
```
tclean(vis='sexb.ms.contsub',imsize=300,cell='10arcsec',specmode='cube',restfreq='1420.405752MHz',imagename='clean',
weighting='briggs',robust=0.2,niter=100000,threshold='3.7mJy',mask='tmp_mask5.im',interactive=True)
```
This launches a viewer where we can interact with the mask because we specified `interactive=True`:
![Interactive clean view](https://github.com/eakadams/ihow-hi/blob/main/tutorial_images/interactive_clean_view.jpg)

You will want to select regions using the right mouse button to erase from the clean mask. For the noise channels, you can draw a box that is the whole region. These boxes are initially green and then activated by double-clicking inside. Make sure to select `Erase` as the option for the action. We have to page through channel by channel and do something for each channel (with drawmask, we only had to do soemthing where there was emission). This is tedious and a reasonable motivation to instead have imaged only relevant channels, with just a few for noise around source. You can change the display parameters to make things easier (e.g., change contour colors or image display).
An example of how you will select emission to erase:
![Erase example](https://github.com/eakadams/ihow-hi/blob/main/tutorial_images/interactive_erase.jpg)

Once you hit channels with emission (starting in 87) be careful as you now want to erase the noise peaks but not the main mask that contains the source. You can page back and forth in channels to check for spectrally contiguous emission before deciding to remove something.
An example of a channel where only some mask areas should be erased:
![Source plus noise peaks](https://github.com/eakadams/ihow-hi/blob/main/tutorial_images/interactive_clean_emission.jpg)

The last channel with emission is 147; then evertyhing needs to be erased after that.

Once you have paged through all the channels, play through a couple of times to make sure you have erased all parts of the mask that you should and that only real emission parts are left (but note that an uncleaned full-res image is dispalyed, so the mask and image don't always match up)

Once you're happy, press the blue arrow to continue the cleaning uninterrupted, using the mask you have created/edited.

## Write data products to fits
It is useful to write out our key data products to fits files, the "flexible image transport system", which is standard image format used in astronomy and thus allows the data to be used in other programs. The saved fits files are also available as part of the tutorial data and thus can be used to progress:
```
exportfits(imagename='clean.image',fitsimage='sexb_cube.fits',velocity=True,optical=True)
```
Note that I generally write a cube out using velocity, as that is more physical and make analysis easier. I also tend to optical velocity, as that enables the best comparison to multiwavelength data, but that if you have high velocity resolution or large bandwidths, the non-linearity in the conversion from frequency to optical velocity is important.

```
exportfits(imagename='clean.mask',fitsimage='clean_mask.fits')
```
In this case, writing out the cleanmask, I left it in frequency as I mostly creating this mask as a record so that I can use it again in CASA or the tutorial, without having to redo the interactive masking.

## What I would like

This is what I wanted to do above but didn't work
```
im.open()
#Ignore the error message - doesn't matter.
im.drawmask(image='tmp_mask5.im',mask='selected_mask5.im')
#select emission and then exit by clicking blue arrow
#Do this after done
im.done()
```

Combine the two masks
```
immath(imagename=['tmp_mask5.im','selected_mask5.im'],mode='evalexpr',expr='iif(IM0>0.5 && IM1>0.5,1,0)',outfile='final_clean_mask.im')
```

## Notes

Note that it would be possible to combine some of these clips, or smooth the data earlier in making the mask. But the idea is also to step through the process and understand what is happening as the clean mask is built. It is of course possible to be more efficient with this, and using something like SoFiA that links a mask / deals with the noise for you is also an excellent approach.

CASA also now offers functionality within `tclean` for smartly creating masks. You can also explore that.