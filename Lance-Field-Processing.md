###Suggestion for Image Delivery to Lance during cruise:

**Price per MB = 100NOK via Iridium!**

1. Run [ExtractBarents.py](https://github.com/npolar/RemoteSensing/blob/master/RoutineProcessing/ExtractBarents.py) on incoming scenes.
   This creates the following output:
   * a calibrated (dB) map projected GeoTIFF (around 550MByte)
   * a map projected JPEG (around 9MByte)
   * a small JPEG (50kB) ???use larger file size???
   * examples for the recent days at \\\berner\satellittdata\Radarsat\Flerbruksavtale\ArcticOcean_Svalbard\2014\02_February
2. Send all "small JPEG" falling in ???WHICH AREA OF INTEREST??? to Lance
3. From this selection, Lance requests higher resolution scenes, which then are send. 
   * Suggestion: 25% reduction in jpeg to stay at 0.5MByte or 50% to stay at 2MB

Scene transfer to Lance: Move images to ADD_FOLDER_NAME from where they auomatically are transferred.