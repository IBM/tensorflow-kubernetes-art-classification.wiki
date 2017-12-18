Welcome to the tensorflow-kubernetes-art-classification wiki!

# Short Name

Classify Art using TensorFlow model on Kubernetes

# Short Description

Train an image classification model using TensorFlow and running on a Kubernetes cluster.

# Offering Type

Cognitive

# Introduction

This Code Pattern shows how to build your own data set and train a model for image classification.  The models are available in  TensorFlow and are run on a Kubernetes cluster.  The demonstration code pulls data and labels from the New York Metropolitan Museum of Art website and Google BigQuery.  IBM Cloud container service provides the Kubernetes cluster.  Developers can modify the code to build different image data sets and select from a collection of public model such as Inception, VGG, Resnet, Alexnet, Mobilenet, etc.  

# Author

By Ton Ngo, Winnie Tsang

# Code

https://github.com/IBM/tensorflow-kubernetes-art-classification

# Demo

N/A

# Video

https://youtu.be/I-8xmMxo-RQ

# Overview

The ability to process and understand a digital image has wide application and has been an active area of research and development for many years.   Recent advances in Deep Learning have brought significant improvements to image recognition and classification, to the degree that many neural network models are now available publicly that offer state-of-the-art performance.  If your application requires recognizing some characteristics of an image, you can leverage one of these models to train and deploy a neural network to serve your application.  

To explain this process in practice, in this Code Pattern we will use Deep Learning to train an image classification model.  For the specific, we will use data from the art collection at the New York Metropolitan Museum of Art and the metadata from Google BigQuery. We will use the Inception model implemented in TensorFlow and we will run the training on a Kubernetes cluster. We will save the trained model and load it later to perform inference. To use the model, we provide as input a picture of a painting and the model will return the likely culture, for instance Italian Florence art.  You can adapt the data by choosing some other attributes to classify the art collection, for instance author, time period, etc.  You can choose an entirely different source of data, or a different category for classification along with different ways to create the labels. You can also choose other models such as VGG, Resnet, Alexnet, Mobilenet, etc.

Depending on the compute resource available, you can choose the number of images to train, the number of classes to use, etc.   For the purpose of showing the full working process, we will select a small set of images and a small number of classes to allow the training to complete within a reasonable amount of time. With a large data set, the training may take days or weeks.

When the reader has completed this Code Pattern, they will understand how to:

* Collect and process the data for Deep Learning in TensorFlow
* Configure and deploy TensorFlow to run on a Kubernetes cluster
* Train an advanced image classification Neural Network
* Use TensorBoard to visualize and understand the training process


# Flow

![](https://raw.githubusercontent.com/IBM/tensorflow-kubernetes-art-classification/master/doc/source/images/architecture.png)

1. Inspect the available attributes in the Google BigQuery database for the Met art collection
2. Create the labeled dataset using the attribute selected
3. Select a model for image classification from the set of available public models and deploy to IBM Cloud
4. Run the training on Kubernetes, optionally using GPU if available
5. Save the trained model and logs
6. Visualize the training with TensorBoard
7. Load the trained model in Kubernetes and run an inference on a new art drawing to see the classification

# Included components

* [TensorFlow](http://www.tensorflow.org): An open-source library for implementing Deep Learning models
* [Image classification models](https://github.com/tensorflow/models/tree/master/research/slim): A set of models for image classification implemented using the TensorFlow Slim high level API
* [New York Metropolitan Museum of Art](https://metmuseum.org): The museum hosts a collection of over 450,000 public art artifacts, including paintings, books, etc.
* [Google metadata for the Met Art collection](https://bigquery.cloud.google.com/dataset/bigquery-public-data:the_met?pli=1): a database containing metadata for over 200,000 items from the art collection at the New York Metropolitan Museum of Art
* [Kubernetes cluster](https://kubernetes.io): An open-source system for orchestrating containers on a cluster of servers
* [IBM Cloud Container Service](https://console.ng.bluemix.net/docs/containers/container_index.html?cm_sp=dw-bluemix-_-code-_-devcenter): A public service from IBM that hosts users applications on Docker and Kubernetes


# Featured technologies

* [TensorFlow](https://www.tensorflow.org): Deep Learning library
* [TensorFlow models](https://github.com/tensorflow/models/tree/master/research/slim): public models for Deep Learning
* [Kubernetes](https://kubernetes.io):  Container orchestration

# Blog

[Visualizing High Dimension data for Deep Learning](https://docs.google.com/document/d/1CPjT6t_8UXS_2wLQQc1HUabePKwjkb4gh83Nl6kL8_0/edit?usp=sharing)

# Links
* [IBM Cloud Container Service](https://console.ng.bluemix.net/docs/containers/container_index.html?cm_sp=dw-bluemix-_-code-_-devcenter): A public service from IBM that hosts users applications on Docker and Kubernetes
* [TensorFlow](http://www.tensorflow.org): An open-source library for implementing Deep Learning models
* [Kubernetes cluster](https://kubernetes.io): An open-source system for orchestrating containers on a cluster of servers
* [New York Metropolitan Museum of Art](https://metmuseum.org): The museum hosts a collection of over 450,000 public art artifacts, including paintings, books, etc.
* [Google metadata for Met Art collection](https://bigquery.cloud.google.com/dataset/bigquery-public-data:the_met?pli=1): A database containing metadata for over 200,000 items from the art collection at the New York Metropolitan Museum of Art
* [Google BigQuery](https://bigquery.cloud.google.com): a web service that provides interactive analysis of massive datasets
* [Image classification models](https://github.com/tensorflow/models/tree/master/research/slim): A set of models for image classification implemented using the TensorFlow Slim high level API. 