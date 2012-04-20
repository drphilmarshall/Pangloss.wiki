Stefan's convergence maps are now available, on request. Each map can be read in as a kappamap object, which includes a method for looking up convergence values at specified sky positions. Here is what Stefan's first map looks like, when reformatted to FITS and viewed in ds9:

![Example convergence map from Stefan Hilbert]
(http://www.slac.stanford.edu/~pjm/H0/lightcones/GGL_los_8_0_0_N_4096_ang_4_rays_to_plane_37_f.jpg)

The issue is the interpretation of the pixel numbers. Pixel 0,0 is in the bottom left hand corner in the ds9 view, and the physical coordinate system is used for connecting the image pixel numbers to the coordinates in Stefan's catalogs. Here is some test output from kappamap.py - Stefan, Sherry, can you check the physical coordinates please? What are the correct coordinates for pixel 2184, 2263? The map is the one in GGL_los_8_0_0_N_4096_ang_4_rays_to_plane_37_f.kappa.

>  Looking up kappa value at position 2184 , 2263  in the image coordinate system
>    - physical coordinates: 0.00232653752829 0.00367303177544 (radians)
>    - approximate world coordinates: 359.867675781 0.21044921875 (degrees)
>    - ds9 image coordinates: 2185 2264
>    - Value of kappa =  0.0169250555336
>    - Compare with expected value: 0.0169251

