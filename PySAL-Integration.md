Here we keep notes about developing PySAL Processing scripts.

Scripts implemented so far:

* [Moran’s I Global Autocorrelation Statistic](https://github.com/anitagraser/QGIS-Processing-tools/blob/master/2.6/scripts/morans.py) - [pysal.esda.moran.Moran](http://pysal.readthedocs.org/en/v1.8/library/esda/moran.html#esda-moran-moran-s-i-measures-of-spatial-autocorrelation)
* [Local Moran Statistics](https://github.com/anitagraser/QGIS-Processing-tools/blob/master/2.6/scripts/local_morans.py) - [pysal.esda.moran.Moran_Local](http://pysal.readthedocs.org/en/v1.8/library/esda/moran.html#pysal.esda.moran.Moran_Local)

Implementation details to consider

* abstract the contiguity builder to work with OGR/QGIS data sources --> already work in progress
* write weights to text file for reuse