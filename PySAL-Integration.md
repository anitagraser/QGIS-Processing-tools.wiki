Here we keep notes about developing PySAL Processing scripts.

Scripts implemented so far:

* [Moran’s I Global Autocorrelation Statistic](https://github.com/anitagraser/QGIS-Processing-tools/blob/master/2.6/scripts/morans.py) - [pysal.esda.moran.Moran](http://pysal.readthedocs.org/en/v1.8/library/esda/moran.html#esda-moran-moran-s-i-measures-of-spatial-autocorrelation)
* [Local Moran's](https://github.com/anitagraser/QGIS-Processing-tools/blob/master/2.6/scripts/local_morans.py) - [pysal.esda.moran.Moran_Local](http://pysal.readthedocs.org/en/v1.8/library/esda/moran.html#pysal.esda.moran.Moran_Local)
* [Moran’s I Global Autocorrelation Statistic for rates](https://github.com/anitagraser/QGIS-Processing-tools/blob/master/2.6/scripts/morans_rate.py) - [pysal.esda.moran.Moran_Rate](http://pysal.readthedocs.org/en/v1.8/library/esda/moran.html#pysal.esda.moran.Moran_Rate)
* [Local Moran's for rates](https://github.com/anitagraser/QGIS-Processing-tools/blob/master/2.6/scripts/local_morans_rate.py) - [pysal.esda.moran.Moran_Local_Rate](http://pysal.readthedocs.org/en/v1.8/library/esda/moran.html#pysal.esda.moran.Moran_Local_Rate)

**Implementation details to consider**

* How to structure the PySAL toolbox? - Similar to structure of other providers, e.g.

![GDAL/OGR](https://www.dropbox.com/s/q7e4ijrhv5wiubt/Screenshot%202015-02-04%2014.24.20.png?dl=0).

* Abstract the contiguity builder to work with OGR/QGIS data sources --> already work in progress
* Output handling: Output can be spatial layer (--> load in QGIS) or numeric results (--> show as HTML in results viewer?)
* Write weights to text file for reuse

**Testing**

The aim is to write tests which should reproduce the results presented in the [PySAL tutorials](https://pysal.readthedocs.org/en/latest/users/tutorials/autocorrelation.html#moran-s-i).

We are currently trying to get [a first unit test for the Moran's script](https://github.com/anitagraser/QGIS-Processing-tools/blob/master/test/test_morans.py) working.