# Overview
TensorOnSpark is the scalable distributed framework for deep learning. It can run the [TensorFlow](https://www.tensorflow.org) programs seamlessly on top of [Spark](http://spark.apache.org) with the novel notion `SparkSession`, the distributed machine learning context. Users can write the machine learning and deep neural network programs with ordinary TensorFlow interface, and run them in the distributed manner without aware of the underlying mechanisms. 
Compared to the 
distributed mode of the Tensorflow nodes, TensorOnSpark does better computer resource management and faster large-volume data processing with the reliable and scalable distributed systems, e.g., Hadoop and Spark, and less network traffic.

TensorOnSpark is distinguished for the following features:
* Easy large-volume data preparation;
* Efficient computer resource allocation;
* Reliable and flexible parallel parameter updating. 
* Highly compatible with Tensorflow
* Low network traffic and high learning accuracy. 
  

# SparkSession
SparkSession is the core module of TensorOnSpark. Each TensorFlow session (including the graph and the associated parameter values) corresponds to an instance of SparkSession. SparkSession exposes to the users the single instance of the TensorFlow model graph and model parameters to the users. With SparkSession, users can build the training model exactly as if to build the TensorFlow learning model in the single computer, and let SparkSession handle the distributed training on the distributed RDD datasets and the synchronization of the distributed model parameter values. 

The architecture of SparkSession is shown in Fig. 1. 

![SparkSession Architecture](http://i.cs.hku.hk/~fliang/project/tensorspark/figure/color_sparksession_arch.png)  
Fig. 1 Architecture of SparkSession 

SparkSession applies the master-slave architecture, where the master is the application master of a Spark job and the slaves are the Spark executors. The master maintains the single instance of the TensorFlow graph and parameter values and hosts the Tensor Parameter Server (TPS) for parallel parameter updating. Each worker feeds forward a partition of the RDD data as the training input and synchronizes with TPS periodically to update the trained parameter values. 


(Cont.)The details introduction of the running mechanism and design consideration are coming soon. 