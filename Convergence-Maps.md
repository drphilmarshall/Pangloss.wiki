Stefan's convergence maps are now available, from his SLAC account or via Phil's website (see the README for the link). Each map can be read in as a kappamap object, which includes a method for looking up convergence values at specified sky positions. Here is what Stefan's first map looks like, when reformatted to FITS and viewed in ds9:

![Example convergence map from Stefan Hilbert](http://www.slac.stanford.edu/~pjm/H0/lightcones/GGL_los_8_0_0_N_4096_ang_4_rays_to_plane_37_f.ds9.jpg)

The issue is: does the map get transposed/rotated etc on read-in? 