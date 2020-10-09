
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





