# BigData Sandbox for Data Engineering, Analytics, and ML - VM Setup Summary

This virtual machine is configured for hands-on big data and analytics experiments using the following technologies:

## Installed Components

* Ubuntu 22.04.5 LTS
* Hadoop 3.4.1 (Pseudo-distributed mode)
* Apache Spark 3.5.1
* Apache Pig 0.17.0
* Apache Flink 1.15.x
* MongoDB 4.4 (due to CPU instruction set compatibility)
* Jupyter Notebook with:
   * Python 3 kernel
   * PySpark integration
   * Findspark support
* Zeppelin 0.12.0
   * Intended for integration with Spark, Hadoop, and MongoDB
* Docker (currently uninstalled, used for MongoDB testing)

## Configuration Highlights

HDFS set up for local experimentation (hdfs://localhost:9000)
Pig works in both local and MapReduce modes
Spark accessible via Jupyter
MongoDB manually configured with a compatible version (no AVX on CPU)
Jupyter Notebook accessible on http://localhost:8888

## System Requirements Observed

RAM: 8–16 GB recommended for smooth parallel execution
CPU: At least 4 cores (no AVX required by MongoDB 4.4)
Disk: Minimum 20–30 GB free (Hadoop, Spark, MongoDB logs + datasets)