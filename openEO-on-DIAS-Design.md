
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

To run parallel multi-user workloads, you need a flexible and fast way to allocate and assign resources. This is referred to as a resource manager, or orchestrator. Well known choices include Slurm (HPC), Kubernetes and YARN (Hadoop). Processing tools like Spark and Dask usually are also capable of running standalone, without the additional layer, but at the cost of having fewer capabilities.

For this deployment, we choose Kubernetes:
1. Kubernetes has a lot of traction for the moment (actually being hyped a bit), but there is a large ecosystem around it of tooling that simplifies certain tasks.
2. Spark runs on it out of the box. Both natively, and using a 'Spark Operator', which we used here.
3. It integrates with Docker: openEO allows users to select different runtime environments, in the form of a Docker image.
4. It allows isolating jobs of multiple users (namespaces), which is needed for security.
5. Running user jobs in separate pods allows recording usage. (Memory, CPU)
6. Nodes can be added to the cluster dynamically to scale out when needed.
7. An increasing number of clouds have managed Kubernetes offerings.

It should be noted that we are not yet sure whether this choice is optimal, as there are also some well known downsides: Kubernetes is a complex system, and requires skilled personnel to operate. It adds a complex layer on top of an already complex virtual infrastructure (OpenStack), that can make troubleshooting issues difficult. So the question is whether the advantages outweigh the operational cost.

Our preference would be to have a 'serverless' or managed Kubernetes option in the DIAS's, where most of the complexity is hidden by the specialized IT companies that operate public clouds. 

The following diagram gives an overview of the current deployment:

![deploymnet diagram](https://raw.githubusercontent.com/Open-EO/openeo-geotrellis-kubernetes/master/openEO-DIAS-deployment.png)

# Lessons learned

## Kubernetes

The developer friendly definition of resources in Kubernetes is one of its strong points, and that is really visible in the very few and simple configuration files that define the complete setup. As a result of using the 'configuration as code' paradigm, our deployment is fully reproducible, while git takes care of versioning.

Also the setup of Kubernetes itself was relatively straightforward, and the [guide](https://creodias.eu/faq-other/-/asset_publisher/SIs09LQL6Gct/content/how-to-configure-kubernetes) provided by CreoDIAS worked. Note that this doesn't prove that Kubernetes itself will also be easy to operate.

For scalability, we tested and confirmed that new VM's can be added to the Kubernetes cluster dynamically, without downtime.

## Data access
For data access, we configured a Sentinel-2 L2A collection, backed by the full CreoDIAS catalog. In this case we still read the JPEG2000 files from a mounted directory, but we plan to switch to accessing object storage directly. Performance benchmarks do still need to be carried out, possibly using different versions of JPEG2000 libraries in GDAL.

As users of Copernicus data on DIAS, it is unfortunate that data is provided in many different formats (Sentinel-1 uses uncompressed, non-cloud optimized Geotiff, Sentinel-2 uses JPEG2000, Sentinel-3/5p uses NetCDF). The result is that access to all these formats needs to be tested and tuned, which impacts the final quality that a user will experience. 

We also note that not all data is available: rolling time windows are used, and availability depends on geographic location. 

## Scalability

Scalability is important to allow processing global datasets. We already mentioned that our cluster can be expanded on demand.
We have also been running tests and benchmarks on Spark, to assess performance. The advantage of Spark is that it keeps data in memory, and only falls back to disk caching when memory is full. This greatly improves performance compared to more traditional workflows, where subsequent processing steps involve reading from and writing to disk at each step. In practice, we do note that the 'working dataset' should not drastically exceed memory available in Spark: this will cause a too large reliance on disk, and slow down the overall processing. In some cases, we've seen node failures because the dataset can even exceed available hard disk space. (Which is not unimaginable given the size of Copernicus data archives.)

Based on these observations, we want to design the processing system to work in a tile based manner, so that Spark jobs can be made to process a spatially limited region (for instance the size of a Sentinel-2 tile: ~ 100km x 100km). We note that this can still correspond to huge data requirements, given the high resolutions in space and time, and the fact that data from multiple sensors can be combined.
