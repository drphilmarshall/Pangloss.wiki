Stefan's convergence maps are now available, from his SLAC account or via Phil's website (see the README for the link). Each map can be read in as a kappamap object, which includes a method for looking up convergence values at specified sky positions. Here is what Stefan's first map looks like, when reformatted to FITS and viewed in ds9:

![Example convergence map from Stefan Hilbert](http://www.slac.stanford.edu/~pjm/H0/lightcones/GGL_los_8_0_0_N_4096_ang_4_rays_to_plane_37_f.ds9.jpg)

The issue is: does the map get transposed/rotated etc on read-in? Pixel 0,0 is in the bottom left hand corner in this view. Here is some test output from kappamap.py - Stefan, can you check these numbers please?
The map is the one in GGL_los_8_0_0_N_4096_ang_4_rays_to_plane_37_f.kappa.

>  Looking up kappa value at position 2184 , 2263  in the image coordinate system
>    - physical coordinates: 0.00232653752829 0.00367303177544 (radians)
>    - approximate world coordinates: 359.867675781 0.21044921875 (degrees)
>    - ds9 image coordinates: 2185 2264
>    Value of kappa =  1.17720580101
>  Compare with expected value: 1.17721
>   
>  Looking up kappa value at position 2263 , 2184  in the image coordinate system
>    - physical coordinates: 0.00367303177544 0.00232653752829 (radians)
>    - approximate world coordinates: 359.790527344 0.13330078125 (degrees)
>    - ds9 image coordinates: 2264 2185
>    Value of kappa =  0.0169250555336
>  Compare with expected value: 0.0169251
>   
>  Looking up kappa value at position 0 , 0  in the image coordinate system
>    - physical coordinates: -0.0348980629244 -0.0348980629244 (radians)
>    - approximate world coordinates: 2.00048828125 -1.99951171875 (degrees)
>    - ds9 image coordinates: 1 1
>    Value of kappa =  -0.0222246814519
>  Compare with expected value: -0.0222247
