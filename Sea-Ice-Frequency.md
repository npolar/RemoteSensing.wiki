## Explanation of the script found [here](https://github.com/npolar/RemoteSensing/blob/master/IcePersistency/IcePersistency.py)

### def Bin2GeoTiff(infile,outfilepath )

This function takes the NSIDC charts, being a flat binary string, and converts them to GeoTiff. Some details here: [Reading NSIDC Files](http://geoinformaticstutorial.blogspot.no/2014/02/reading-binary-data-nsidc-sea-ice.html)

The GeoTiff files are map projected to EPSG:3411, being the NSIDC-specific projection. There also exists a GeoTiff reprojected to EPSG:3575 which is the NP-standard for Barents/Fram-Strait. Details on how to map project are found here: [Map Projection NSIDC charts](http://geoinformaticstutorial.blogspot.no/2014/03/geocoding-nsidc-sea-ice-concentration.html)

![Map Projected NSIDC chart](http://4.bp.blogspot.com/-Al054YoDDtY/UxREKgHFnuI/AAAAAAAAPtc/J57iWeT-gKk/s1600/nsidc_coord.jpg)
![Projected to EPSG3575](http://1.bp.blogspot.com/-ZdfLCoZEk2w/UxREtbSHBXI/AAAAAAAAPtg/L43VkxeYshQ/s1600/nsidc_coord_3575.jpg)

### def CreateIcePercistanceMap(inpath, outfilepath)

This function creates the [ice persistence charts](http://nsidc.org/data/docs/daac/nsidc0051_gsfc_seaice.gd.html). The function loops through each concentration map, if the value is larger than 38 = 15.2%, the value of "100.0 / NumberOfDays" is added --> if there is ice every single day, that pixel will be "100"

`       #Array calculation with numpy -- much faster
        outarray = numpy.where( (iceraster >=  38), (outarray + ( 100.0 / NumberOfDays ) ) , outarray)
        outarray = numpy.where( (iceraster ==   251), 251 , outarray)
        outarray = numpy.where( (iceraster ==   252), 252 , outarray)
        outarray = numpy.where( (iceraster ==   253), 253 , outarray)
        outarray = numpy.where( (iceraster ==   254), 254 , outarray)
        outarray = numpy.where( (iceraster ==   255), 255 , outarray)`

The output is also available as EPSG:3575

First draft of script: 
* How to read the NSIDC charts into Geotiff: 
* How to apply map projection to NSIDC charts: 