Here we keep notes about developing PySAL Processing scripts.

As a proof of concept and to get to know both systems, we are currently writing scripts which add PySAL functionality to Processing. In the future, it should be more convenient to [create a dedicated PySAL provider (plugin)](https://github.com/volaya/processing_pysal) with all relevant tools.

Scripts implemented so far:

* [Moran’s I Global Autocorrelation Statistic](https://github.com/anitagraser/QGIS-Processing-tools/blob/master/2.6/scripts/morans.py) - [pysal.esda.moran.Moran](http://pysal.readthedocs.org/en/v1.8/library/esda/moran.html#esda-moran-moran-s-i-measures-of-spatial-autocorrelation)
* [Local Moran's](https://github.com/anitagraser/QGIS-Processing-tools/blob/master/2.6/scripts/local_morans.py) - [pysal.esda.moran.Moran_Local](http://pysal.readthedocs.org/en/v1.8/library/esda/moran.html#pysal.esda.moran.Moran_Local)
* [Moran’s I Global Autocorrelation Statistic for rates](https://github.com/anitagraser/QGIS-Processing-tools/blob/master/2.6/scripts/morans_rate.py) - [pysal.esda.moran.Moran_Rate](http://pysal.readthedocs.org/en/v1.8/library/esda/moran.html#pysal.esda.moran.Moran_Rate)
* [Local Moran's for rates](https://github.com/anitagraser/QGIS-Processing-tools/blob/master/2.6/scripts/local_morans_rate.py) - [pysal.esda.moran.Moran_Local_Rate](http://pysal.readthedocs.org/en/v1.8/library/esda/moran.html#pysal.esda.moran.Moran_Local_Rate)

**Processing tickets related to pySAL integration**

* [[OPEN] Add a "multiple input" option for attributes and other data types](http://hub.qgis.org/issues/12599) - To integrate max-p regionalization, it would be helpful to have a way to pass a "range of columns" (in this case all the years) to the script.
* [[OPEN] Add list or array output type](http://hub.qgis.org/issues/12600) - In order to be able to output some results (e.g. Local Moran's I values) for further use in other Processing scripts, it would be useful to have a list or array [output type in Processing](http://docs.qgis.org/2.6/en/docs/user_manual/processing/console.html#creating-scripts-and-running-them-from-the-toolbox)

**Implementation details to consider**

* Abstract the contiguity builder to work with OGR/QGIS data sources --> already work in progress
* Write weights to text file for reuse
* Output handling: 
 * Output can be spatial layer (--> load in QGIS) or numeric results (--> show as HTML in results viewer)
 * To facilitate interpretation of results, it would be nice to automatically load an appropriate style
* How to structure the PySAL toolbox? 
 * Similar to structure of other providers, e.g. ![GDAL/OGR](https://underdark.files.wordpress.com/2015/02/gdal.png). 
 * based on the [PySAL sub package structure](https://pysal.readthedocs.org/en/latest/library/index.html#sub-packages) to keep the structure easily recognizable for people used to PySAL



**Testing**

The aim is to write tests which should reproduce the results presented in the [PySAL tutorials](https://pysal.readthedocs.org/en/latest/users/tutorials/autocorrelation.html#moran-s-i).

Tests are located in [the tests folder](https://github.com/anitagraser/QGIS-Processing-tools/tree/master/tests) and are supposed to be run in the QGIS Python Console.