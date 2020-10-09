
This page tries to give some insight in the technical implementation of openEO on DIAS. We'll discuss the overall setup, as well as the lessons learned so far.

# Backend selection
The openEO [Geotrellis](https://github.com/locationtech/geotrellis) backend, originally developed to run on [Terrascope](https://docs.terrascope.be/#/Developers/WebServices/OpenEO/OpenEO), was used for the CreoDIAS deployment.

This backend consists of 3 components:
1. A [Python webservice](https://github.com/Open-EO/openeo-python-driver/) written in Flask
2. A [Python library](https://github.com/Open-EO/openeo-geopyspark-driver) to implement openEO processes and support Python UDF's
3. A Scala library to implement [openEO processes](https://processes.openeo.org/) in Geotrellis and [Spark](https://spark.apache.org/)

This backend has some properties that make it suitable for use on DIAS:
1. For data access, it queries opensearch catalogs [1](https://finder.creodias.eu/) [2](https://docs.terrascope.be/#/Developers/WebServices/TerraCatalogue/TerraCatalogue) and accesses the native (Copernicus) products using GDAL and Geotrellis. 
2. It relies on Spark to parallellize processing, a component that offers fault tolerance, which is useful for cloud native processing, and has also proven to be scalable. Additionally, it can run on different types of clusters out of the box.

This does not imply that [other backends](https://openeo.org/software.html#back-ends) are not suitable, anyone looking to run their own version of openEO should choose an implementation that they are comfortable with.

# Deployment

To deploy on DIAS, we did not choose the easiest option, but instead wanted to work on something that has the potential to become an operational, multi-user, openEO service. This implies taking into account security aspects, scalability, automation and monitoring & metrics.
The Geotrellis backend also runs on a laptop, so the easiest setup would have been to set it up on a single manually created VM.
