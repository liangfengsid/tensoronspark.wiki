# Overview
TensorOnSpark is the scalable distributed framework for deep learning. It can run the [TensorFlow](https://www.tensorflow.org) programs seamlessly on top of Spark with the novel notion `SparkSession`, the distributed machine learning context. Users can write the machine learning and deep neural network programs with ordinary TensorFlow interface, and run them in the distributed manner without aware of the underlying mechanisms.

# SparkSession
SparkSession holds the unique version of each TensorFlow model graph and the consistent model parameters. 