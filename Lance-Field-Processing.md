###Suggestion for Image Delivery to Lance during cruise (23 August - 14 September 2014)

**Price per MB = 100NOK via Iridium!**

The following steps every morning except weekends:

1. Download new Radarsat images as described here [[internal link]](http://wiki.npolar.no/wiki/index.php/Data_from_Radarsat-2_flerbruksavtale#Downloading_the_Data): 

2. Run [ExtractBarents.py](https://github.com/npolar/RemoteSensing/blob/master/RoutineProcessing/ExtractBarents.py) on incoming scenes.
   This creates the following output:
   * a calibrated (dB) map projected GeoTIFF (around 1GByte)
   * a map projected JPEG (around 18MByte)
   * 50% / 40% / ... / 10% reduced jpeg and GeoTIFF with smaller file sizes
   * examples for the recent days at \\\berner\satellittdata\Radarsat\Flerbruksavtale\ArcticOcean_Svalbard\2014\08_August

3. Target Area for images is ????

4. Scene transfer to Lance: Move images to ADD_FOLDER_NAME from where they automatically are transferred.
   * Use http://winscp.net/eng/download.php#download2 and your account
   * Choose ???WHICHFOLDER???
   * Maximum File Size of all files of a day must not exceed ????MByte
   * Send all images of Framstrait 10% reduced and target area ???% reduced

5. Create a jpg-map with lat-long grid using the ISKART.mxd file located at \\berner\satellittdata\Radarsat\Flerbruksavtale\

6. Transfer this map to Lance just as in point 4 

7. Other requests send by mail to Max.

