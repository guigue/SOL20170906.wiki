# SOL2017-09-06T12:55 Data and Programs

This repository contains a sample of the data used to produce the paper **_The September 6, 2017 X9 {\em super} flare observed from submillimeter to Mid-IR_**, Giménez de Castro, C.G., Raulin,J.-P., Valle Sila, J.F., Simões, P.J.A, Kudaka, A.S. & Valio, A. (2018) submitted to _Space Weather_. 

1. The zip file has the 30 THz (10 um) images. It is a subsample of the total with only 1 frame every 10 sconds.  Frames are FITs files that can be read with any FITS reader. We used the python package [https://www.astropy.org](astropy.io.fits). Read the header file to know what calibration procedures have been applied. The files have no [https://fits.gsfc.nasa.gov/fits_wcs.html](World Coordinate System (WCS)). 

1. Files rs1170906.1100 and rs1170906.1200 are the Solar Submillimeter Telescope data (at 212 and 405 GHz). To read these files the python packages [CRAAM Instruments](https://github.com/guigue/CRAAM-Instruments) can be used. The file **beam_pos.asc** contains the position of each receiver respect to the antenna coordinate system.  Beams are: 1 to 4, at 212 GHz; 5 and 6 at 405 GHz.



