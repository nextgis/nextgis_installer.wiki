## Additional steps for installer:

#### QGIS

Before installation:
<no steps>

After installation:

1) Create desktop icon to NextGIS QGIS ngq.bat file;

2) Create entry in Start menu to NextGIS QGIS ngq.bat file;

3) Create entry in Start menu to NextGIS QGIS user guide UserGuide.pdf;


#### GDAL
...

## Packages structure

```
+ common libraries
| - Qt
     | - Qt4
     | - Qt5
| - QWT
| - QWT Polar
| - QCA
| - cURL
| - OpenSSL
| - expat
| - Tiff
| - iconv
| - jbig
| - jpeg
| - jpeg12
| - json-c
| - png
| - lzma
| - VC redistribute (msvcp120, msvcr120)
| - pq
| - sqlite3
| - xml2
| - zlib
| - ecw
| - mrsid
|
+ python
| - python (bin/python.dll, lib\Python27\... - тут стандартные пакеты)
| - numpy
| - psycopg2
| - PyQt4
| - sip
| - python-gdal
|
+ spatial libraries
| - GDAL
| - GEOS
| - GeoTIFF
| - HDF
| - proj4
|
+ Utilities
| - gdal-bin
| - curl-bin
| - openssl-bin
| - sqlite-bin
| - proj-bin
|
+ NextGIS QGIS
| - libngqgis-analysis
| - libngqgis-app
| - libngqgis-core
| - libngqgis-gui
| - libngqgis-networkanalysis
| - libngqgispython
| - ngqgis
| - ngqgis-common
| - ngqgis-providers
| - ngqgis-providers-common
| - python-ngqgis
| - manuals (share\doc\ngqgis\UserGuide)
|
+ NextGIS Formbuilder
```