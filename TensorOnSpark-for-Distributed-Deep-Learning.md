# Overview
TensorOnSpark is the scalable distributed framework for deep learning. It can run the [TensorFlow](https://www.tensorflow.org) programs seamlessly on top of [Spark](http://spark.apache.org) with the novel notion `SparkSession`, the distributed machine learning context. Users can write the machine learning and deep neural network programs with ordinary TensorFlow interface, and run them in the distributed manner without aware of the underlying mechanisms. 
Compared to the 
distributed mode of the Tensorflow nodes, TensorOnSpark does better computer resource management and faster large-volume data processing with the reliable and scalable distributed systems, e.g., Hadoop and Spark, and less network traffic. 

# SparkSession
SparkSession is the core module of TensorOnSpark. SparkSession exposes the single instance of the TensorFlow model graph and model parameters to the users. During training, SparkSession replicates the TensorFlow graph to the Spark executors and combine the parameter values periodically in the asynchronous parameter server. 

The architecture of SparkSession is shown in Fig. 1. 

![Architecture of SparkSession](http://i.cs.hku.hk/~fliang/project/tensorspark/figure/color_sparksession_arch.png)  
Fig. 1 Architecture of SparkSession 
