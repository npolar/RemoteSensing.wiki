Based on processing routine found **[here](http://wiki.npolar.no/wiki/index.php/Ice_Chart_Processing)**

* Time period: 1997/98 - 2012/13
* Location: Isfjorden / Kongsfjorden
* The following index per month (Nov-May):
   - average area fast ice plus variance
   - ice persistency
   - (area where ice longer than 14 days)
* Also repeat calculation: Area size where fast ice is longer than 14 days between 15 March and 30 April

##### Creating Mask

* Layer> New Shapefile Layer
* Toggle Edit > Add Feature
* Draw Polygon, double click on last point to end
* Rasterize Polygon into subset raster size (rename a copy of the test output to "mask")
* Raster Calculator: ("isfjordenmask@1" = 2 ) * "isfjordenmask@1"
* Now "0" where area, "2" where mask