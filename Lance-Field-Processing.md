###Suggestion for Image Delivery to Lance during cruise (19-28Feb 2014)

**Price per MB = 100NOK via Iridium!**

The following steps every morning except weekends:

1. Run [ExtractBarents.py](https://github.com/npolar/RemoteSensing/blob/master/RoutineProcessing/ExtractBarents.py) on incoming scenes.
   This creates the following output:
   * a calibrated (dB) map projected GeoTIFF (around 550MByte)
   * a map projected JPEG (around 9MByte)
   * a 40% reduced jpeg (around 2MByte)
   * a 09% reduced jpeg (<100kByte)
   * examples for the recent days at \\\berner\satellittdata\Radarsat\Flerbruksavtale\ArcticOcean_Svalbard\2014\02_February
2. Send all all 40%-reduced-JPEG falling in 79.5°N to 84°N, and 5°E to 30°E to Lance -- 2-4 scenes per day = maximum 10Mbyte per day. This is all from **RADARSAT-2 N-ICE test cruise.kml**  (stored at \\\berner\satellittdata\DataOrders\LanceToktFeb2014 )
3. Alternatively if transfer to slow: higher res around Lance and lower res remaining area,
4. Other requests send by mail to Max.

Scene transfer to Lance: Move images to ADD_FOLDER_NAME from where they automatically are transferred.

### Ordering high-res scene
1. Gunnar will inform Max once position is clear (expected position three days ahead in case large drift)
2. Earliest image can be ordered three days ahead plus some time for KSAT to receive order
3. Max orders two **Fine Quad-Pol SLC between U1 (30 degree) and U15 (40 degree)** from the UiT quota at earliest possible date.
