After creating a clean cube, the next step is to create moments based on the cube, which provide 2D views of the data and are useful in the data analysis and interpretation stages.

## Moment zero map

The first map we will make is the moment zero map. This is a total intensity image of the HI. Here we will make the moment zero map two different ways so that you can see the impact of masking on the moment map.

First, create a moment zero map from the cube, over the channels with signal (previously identified as channels 87~147) without any additional masking:
```
immoments(imagename='clean.image',moments=[0],chans='87~147',outfile='mom0_nomask.im')
```

Note that there will be warnings as this runs; the beam size varies slightly from channel to channel so the task convolves to a common beam and warns about that.

Also create a moment zero map masking with the clean mask:
```
immoments(imagename='clean.image',moments=[0],mask='clean.mask',outfile='mom0_cleanmask.im')
```

Examine these images in the viewer. What do you notice that is similar or different between them? Below is a side-by-side display of the two moment zero maps:
![Moment zero map comparison](https://github.com/eakadams/ihow-hi/blob/main/tutorial_images/mom0_maps.jpg)

Depending on your science goals and your source, you may want to apply different types of masking to create your moment zero map.

### Converting to column density

The units of a moment zero total intensity map are Jy/beam km/s. These are not the most intuitive units, and it's often best to convert to column density, which measures neutral hydrogen atoms per cm^2. You can find equations for how to do this at [this helpful webpage](https://www.atnf.csiro.au/people/Tobias.Westmeier/tools_hihelpers.php).

First, you will need to know the beamsize, so find that for the moment zero map. We will go ahead and use the masked moment zero map for now, but you could also use the unmasked map.

```
imhead(imagename='mom0_cleanmask.im')
```
The restoring beam is 46.14"x43.62".

Now we can do the conversion to column density:
```
immath(imagename='mom0_cleanmask.im',mode='evalexpr',expr='IM0*606*1.823e21/(46.14*43.62)',outfile='nhi_cleanmask.im')
```

The image below shows the NHI map with contours overlaid at [1, 2, 4, 8, 12]x10^20 atoms cm^-2:
![Column density map](https://github.com/eakadams/ihow-hi/blob/main/tutorial_images/nhi.jpg)

## Moment 1 and 2 maps
After the total intensity map, the moment one and moment two maps are then the most useful. The moment one map is the intensity weighted by the velocity, and thus represents the velocity field of the galaxy (e.g., shows the recessional velocity for each pixel). The second moment map is weighted by the velocity squared and represents the dispersion of the gas, if there is a single spectral component. (If there are two or more spectral components, than the second moment is impacted by this.) These moments are made analagously to the first moment, simply specifying a different order. However, these moments are much more sensitive to noise and thus it is advisable to clip them at a higher level. A good practice is to use the moment zero map as a mask - pick a threshold/significance level of that moment zero map and use it to the mask the higher order moments. In this case, we will use 2x10^20, which is ~4-sigma (based on noise in the unmasked moment zero map - an advantage of that map).

First, get the moment one and two maps, applying the clean mask. While we could do this in one call, specifying more than one moment order, than CASA appiles some automatic naming. Instead, we will run separate calls.
```
immoments(imagename='clean.image',moments=[1],mask='clean.mask',outfile='mom1_cleanmask.im')
immoments(imagename='clean.image',moments=[2],mask='clean.mask',outfile='mom2_cleanmask.im')
```

Then mask the moment one and two based on the N_HI map:
```
immath(imagename='mom1_cleanmask.im',mode='evalexpr',expr='IM0',mask='nhi_cleanmask.im>=2e20',outfile='mom1_nhimask.im')
immath(imagename='mom2_cleanmask.im',mode='evalexpr',expr='IM0',mask='nhi_cleanmask.im>=2e20',outfile='mom2_nhimask.im')
```

Explore the moment maps in the viewer. Can you see the impact of adding the moment zero based clipping?

The moment one and two maps:
![Moment one and two maps](https://github.com/eakadams/ihow-hi/blob/main/tutorial_images/mom1_mom2.jpg)

## Write moment maps to fits
By writing your maps to fits, you can then use them in other programs. For example, you can load into astropy and plot HI contours on an optical image. Or you can make more tailored publication quality images by using python.
```
exportfits(imagename='nhi_cleanmask.im',fitsimage='sexb_nhi.fits',velocity=True,optical=True,dropdeg=True)
exportfits(imagename='mom1_nhimask.im',fitsimage='sexb_mom1.fits',velocity=True,optical=True,dropdeg=True)
exportfits(imagename='mom2_nhimask.im',fitsimage='sexb_mom2.fits',velocity=True,optical=True,dropdeg=True)
```
Note that specifying `dropdeg=True` is very helpful as it makes sure you have a 2D image rather than 3- or 4-D, even though the Stokes and frequency axes are empty, which can cause problems when using tools designed around 2D optical images (e.g., astropy)