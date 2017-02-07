# Intro

This document about standard install path for installer files (components).

# Windows

Everything are installed into NextGIS directory. User can select the directory path. Default path is C:\Program Files.

Directories structure:

```
+ NextGIS
|- bin
|- include
|-+ lib
  |-+ ngqgis
  | |- plugins
  |
  |-+ qca
  | |- crypto
  |
  |-+ qt4
    |- plugins
|-+ share
  |-+ qt4
    |- translations
```

# Linux 

**TBD**

# Mac OS X

Everything are installed into NextGIS directory. User can select the directory path. Default path is ~/Applications.

Directories structure:

```
+ NextGIS
|-+ Applications
  |- curl.app
  |- gdal.app
  |- ngqgis.app
...
|-+ Library
  |-+ Frameworks
    |- QtCore.framework
    |- QtGui.framework
    |- QtNetwork.framework
    |- QtOpenGL.framework
    |- QtSql.framework
    |- QtWebKit.framework
    |- QtXml.framework
    |- curl.framework
    |- gdal.framework
    |- geos.framework
    |- geotiff.framework
...
  |-+ Plugins
    |- Qt4
    |- Qt5
...
  |-+ Python
    |-+ 2.7
      |-+ site-packages
        |- numpy
        |- osgeo
...
  |-+ Translations
    |- Qt4
...
|-+ usr 
  |- bin
```

* NextGIS/Applications - applications folder
* NextGIS/Library/Frameworks - common for all programs frameworks folder
* NextGIS/Library/Plugins - plugins folder
* NextGIS/Library/Python - python packages
* NextGIS/Library/Translations - translation files install here 
* NextGIS/usr/bin - folder for symlinks to console applications from applications folder