###Suggestion for Image Delivery to Lance during cruise (19-28Feb 2014)

**Price per MB = 100NOK via Iridium!**

The following steps every morning except weekends:

1. Run [ExtractBarents.py](https://github.com/npolar/RemoteSensing/blob/master/RoutineProcessing/ExtractBarents.py) on incoming scenes.
   This creates the following output:
   * a calibrated (dB) map projected GeoTIFF (around 550MByte)
   * a map projected JPEG (around 9MByte)
   * a 40% reduced jpeg (around 2MByte)
   * a 30% reduced jpeg (around 1MByte)
   * a 10% reduced jpeg (<100kByte)
   * examples for the recent days at \\\berner\satellittdata\Radarsat\Flerbruksavtale\ArcticOcean_Svalbard\2014\02_February
2. Send all  40%-reduced-JPEG falling in 82N, 18E (Lance location) and all remaining with 10%-quicklooks. This is all from **RADARSAT-2 N-ICE test cruise.kml**  (stored at \\\berner\satellittdata\DataOrders\LanceToktFeb2014 )
3. Other requests send by mail to Max.

Scene transfer to Lance: Move images to ADD_FOLDER_NAME from where they automatically are transferred.

### Ordering high-res scene
1. Gunnar will inform Max once position is clear (expected position three days ahead in case large drift)
2. Earliest image can be ordered three days ahead plus some time for KSAT to receive order
3. Max orders two **Fine Quad-Pol SLC between FQ11 (30 degree) and FQ21 (40 degree)** from the UiT quota at earliest possible date.
