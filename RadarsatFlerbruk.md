== Copyright Regulations ==
<br />
Please read carefully and follow strictly these copyright regulations:
<br />
•	We are allowed in most cases “to develop, reproduce and distribute any Value-Added Product” '''“Value-Added Product” means any product that does not retain the pixel structure of the original Product and does include a material addition of other external information by LICENSEE.'''<br />
•	We are not allowed to give images just map projected or calibrated to non-Norwegian institutions – basically nothing resembling the original image is to be given out.<br />
•	The Norwegian Space Centre has to be asked before giving scenes to national project partner institutions, this has then the same restriction as we have.<br />
<br />
This means not even quicklooks or map projected/calibrated images can be given to American, Indian, Danish or other collaborators. The use on foreign ships like Mary Arctica is “borderline” in meeting the license and must be cleared with the Space Centre. Please keep me informed about such use, so I can check with them and keep a log of the usage.<br />
<br />
The Norwegian Space Centre expresses concerns that Radarsat may cancel the whole agreement if copyright-breaches are discovered, so we do have to strictly follow this rules. See also the license agreement at \\berner\satellittdata\Radarsat\Flerbruksavtale\RS2_Single_User_License_agreement.pdf<br />

== Flerbruksavtale ==

Agreements with Norsk Romsenter can be found at \\berner\satellittdata\Radarsat\Flerbruksavtale\Radarsat_Avtaler

== Downloading the Data ==

Downloaded Data is available at \\berner\satellittdata\Radarsat\Flerbruksavtale<br />

NOTE: the \\berner\satellittdata\ folder is not setup to be a working directory. It is meant to be a storage place.

<big>'''Images are downloaded by max.koenig@npolar.no and available at the above location, please download yourself only if absolutely necessary and keep me informed'''</big>

* Go to https://portal.ksat.no/delivery/flerbruk#
* Enter username and password (ask max.koenig@npolar.no)
* '''At present it only works in Firefox or Explorer, not in Chrome!'''
* Zoom to area of interest in map window and choose "search within map"
[[Fil:mapsearch.jpg|800px]]
<br/>
* Choose time period and click "submit"
[[Fil:ksatresults.jpg|800px]]

== Routine for downloaded images ==

For the Arctic Ocean images, this script is run https://github.com/npolar/RemoteSensing/blob/master/ExtractBarents.py

For specific Svalbard images, where land areas are extracted, this script is run, which includes terrain correction: https://github.com/npolar/RemoteSensing/blob/master/ExtractSvalbard.py

For Dronning Maud Land, it is this version: https://github.com/npolar/RemoteSensing/blob/master/ExtractRadarsat_DML.py <br />
<br />

The output contains a calibrated, speckle filtered (for some scripts terrain-corrected) GeoTiff and a JPG of the Radarsat image:<br />
<br />

[[Fil:filelist_flerbruk.jpg]]

== Routine Acquisitions ==

Besides special orders allowed through the agreement, these routine orders are acquired:

=== Antarctica Radarsat flerbruksavtale ===

Located at \\berner\satellittdata\Radarsat\Flerbruksavtale\DronningMaudLand<br />

[[Fil:Radarsat_Request_Map_exported.jpg |600px]]

image coverage:

[[Fil:coverageKenny.jpg|600px]]

=== Arctic Ocean and Svalbard ===

All background images found within this area. Located at \\berner\satellittdata\Radarsat\Flerbruksavtale\ArcticOcean_Svalbard:
<br />

[[Fil:flerbrukarcticAOI.jpg|600px]]