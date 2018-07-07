# SOL2017-09-06T12:55 Data and Programs

In this directory there is the data used to produce the paper **_The September 6, 2017 X9 {\em super} flare observed from submillimeter to Mid-IR_**, Giménez de Castro, C.G., Raulin,J.-P., Valle Sila, J.F., Simões, P.J.A, Kudaka, A.S. & Valio, A. (2018) submitted to _Space Weather_. 

1. The zip file has the 30 THz (10 um) images. It is a subsample of the total. Between 11:38 and 12:10 we included a frame per second (the same used in the paper), afterward we let only 1 frame per 10 sconds.  Frames are FITs file that can be read with any FITS reader. We used the python package Astropy.io.fits.
1. Files rs1170906.1100 and rs1170906.1200 are the Solar Submillimeter Telescope data (at 212 and 405 GHz). To read these files the python packages [CRAAM Instruments](https://github.com/guigue/CRAAM-Instruments) can be used. 



