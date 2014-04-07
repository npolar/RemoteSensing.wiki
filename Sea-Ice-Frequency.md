### Explanation of the script, which is found [here](https://github.com/npolar/RemoteSensing/blob/master/IcePersistency/IcePersistency.py)


### Core of Program
Create filelist including all files for the given month between startyear and stopyear inclusive, then the the following functions follow (see [code](https://github.com/npolar/RemoteSensing/blob/master/IcePersistency/IcePersistency.py)
 for details):

### def Bin2GeoTiff(infile,outfilepath )

This function takes the NSIDC charts, being a flat binary string, and converts them to GeoTiff. Some details here: [Reading NSIDC Files](http://geoinformaticstutorial.blogspot.no/2014/02/reading-binary-data-nsidc-sea-ice.html)

Info on the ice concentration charts: http://nsidc.org/data/docs/daac/nsidc0051_gsfc_seaice.gd.html <br/>
Info on the map projection: http://nsidc.org/data/polar_stereo/ps_grids.html

The GeoTiff files are map projected to EPSG:3411, being the NSIDC-specific projection. There also exists a GeoTiff reprojected to EPSG:3575 which is the NP-standard for Barents/Fram-Strait. Details on how to map project are found here: [Map Projection NSIDC charts](http://geoinformaticstutorial.blogspot.no/2014/03/geocoding-nsidc-sea-ice-concentration.html)
![Map Projected NSIDC chart](http://4.bp.blogspot.com/-Al054YoDDtY/UxREKgHFnuI/AAAAAAAAPtc/J57iWeT-gKk/s400/nsidc_coord.jpg)
![Projected to EPSG3575](http://1.bp.blogspot.com/-ZdfLCoZEk2w/UxREtbSHBXI/AAAAAAAAPtg/L43VkxeYshQ/s400/nsidc_coord_3575.jpg)


### def CreateIcePercistanceMap(inpath, outfilepath)

This function creates the ice persistence charts from the [sea ice concentration charts](http://nsidc.org/data/docs/daac/nsidc0051_gsfc_seaice.gd.html). The function loops through each concentration map, if the value is larger than 38 = 15.2%, the value of "100.0 / NumberOfDays" is added --> if there is ice every single day, that pixel will be "100"

    outarray = numpy.where( (iceraster >=  38), (outarray + ( 100.0 / NumberOfDays ) ) , outarray)
    outarray = numpy.where( (iceraster ==   251), 251 , outarray)
    outarray = numpy.where( (iceraster ==   252), 252 , outarray)
    outarray = numpy.where( (iceraster ==   253), 253 , outarray)
    outarray = numpy.where( (iceraster ==   254), 254 , outarray)
    outarray = numpy.where( (iceraster ==   255), 255 , outarray)

The output is also available as EPSG:3575

### def CreateMaxMinIce(inpath, outfilepath):

This function creates a minimum and maximum map, and as "side-effect" a map showing number of days with ice. The output is available as GeoTIFF and as shapefile, both in EPSG:3411 and EPSG:3575. 

     * maximum = at least one day ice at this pixel
     * minimum = every day ice at this pixel
     * In addition a file simply giving the number of days with ice
         
     * The poly shapefile has all features as polygon, the line shapefile only the max or min ice edge
     * The shapefiles select only the largest polygon such that noise along coast-lines is reduced and
       only the main ice edge shown. Check size value, may need to be adjusted for low ice years when 
       largest polygon very small(?).

![image](https://f.cloud.github.com/assets/2892175/2343571/b523fe7e-a510-11e3-8e1e-7ffd16c2dee6.png)
    
![image](https://f.cloud.github.com/assets/2892175/2354831/456ea810-a5cc-11e3-9148-fa8714bcd96b.png)
### def EPSG3411_2_EPSG3575(infile)

a function reprojecting from EPSG:3411 to EPSG:3575

### def ReprojectShapefile(infile, inproj = "EPSG:3411", outproj = "EPSG:3575")

a function reprojecting shapefiles from EPSG:3411 to EPSG:3575

### Questions:
Should min/max be calculated fro EPSG3575 from reprojected raster or from original one?<br/>
Smooth ice edge shape files to not show single pixels?<br/>
Wrong areas -- remove polygons where DN = 1 and size lesser then x <br/>

###comments
add area for shapes http://gis.stackexchange.com/questions/83869/is-there-any-way-to-add-an-area-column-to-new-shapefile-created-from-raster-with<br/>
smooth http://stackoverflow.com/questions/1849928/how-to-intelligently-degrade-or-smooth-gis-data-simplifying-polygons<br/>

-- thoughts on removing noise: Apply gdal sieve and then(!) burn in landmask since sieve changes coastline
-- for maximum chart -- reraster polygon

