# Processing Routines

### Incoming Radarsat Images
1. Download the images (explained [here [internal link]](http://wiki.npolar.no/wiki/index.php/Data_from_Radarsat-2_flerbruksavtale#Downloading_the_Data) )
2. Run [ExtractBarents.py](https://github.com/npolar/RemoteSensing/blob/master/RoutineProcessing/ExtractBarents.py) for the Arctic and [ExtractRadarsat_DML.py](https://github.com/npolar/RemoteSensing/blob/master/RoutineProcessing/ExtractRadarsat_DML.py) for the Antarctic
3. Move the copies to the correct folders on \\berner\satellittdata\Radarsat\Flerbruksavtale


### Requested Area of Interest

A researchers wishes to receive a data cube containing all images within a given Area of Interest:
* Use [ExtractSvalbard.py](https://github.com/npolar/RemoteSensing/blob/master/RoutineProcessing/ExtractSvalbard.py) for area on Svalbard -- this includes terrain correction!
* Use [ExtractBarents.py](https://github.com/npolar/RemoteSensing/blob/master/RoutineProcessing/ExtractBarents.py) for ocean areas that do not require terrain correction.

