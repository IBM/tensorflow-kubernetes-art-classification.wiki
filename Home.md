Welcome to the tensorflow-kubernetes-art-classification wiki!

# Short Name

Classify Art using TensorFlow model on Kubernetes

# Short Description

Train an image classification model using TensorFlow and running on a Kubernetes cluster.

# Offering Type

Cognitive

# Introduction

This journey shows how to build your own data set and train a model for image classification.  The models are available in  TensorFlow and are run on a Kubernetes cluster.  The demonstration code pulls data and labels from the New York Metropolitan Museum of Art website and Google BigQuery.  IBM Bluemix container service provides the Kubernetes cluster.  Developers can modify the code to build different image data sets and select from a collection of public model such as Inception, VGG, Resnet, Alexnet, Mobilenet, etc.  

# Author

By Ton Ngo, Winnie Tsang

# Code

https://github.com/IBM/tensorflow-kubernetes-art-classification

# Demo

N/A

# Video

https://youtu.be/I-8xmMxo-RQ

# Overview

In this developer journey, we will use Deep Learning to train an image classification model. The data comes from the art collection at the New York Metropolitan Museum of Art and the metadata from Google BigQuery. We will use the Inception model implemented in TensorFlow and we will run the training on a Kubernetes cluster.
We will save the trained model and load it later to perform inference.
To use the model, we provide as input a picture of a painting and the model will return the likely culture, for instance Italian Florence art. The user can choose other attributes to classify the art collection, for instance author, time period, etc. Depending on the compute resource available, the user can choose the number of images to train, the number of classes to use, etc. In this journey, we will select a small set of image and a small number of classes to allow the training to complete within a reasonable amount of time. With a large data set, the training may take days or weeks.

When the reader has completed this journey, they will understand how to:

* Collect and process the data for Deep Learning in TensorFlow
* Configure Distributed TensorFlow to run on a cluster of servers
* Configure and deploy TensorFlow to run on a Kubernetes cluster
* Train an advanced image classification Neural Network
* Use TensorBoard to visualize and understand the training process


# Flow

![](link to architecture.png)

1. Step 1
2. Step 2

# Included components

* [title](link): description

# Featured technologies

* [title](link): description

# Blog

[Visualizing High Dimension data for Deep Learning](https://docs.google.com/document/d/1CPjT6t_8UXS_2wLQQc1HUabePKwjkb4gh83Nl6kL8_0/edit?usp=sharing)


# Links

* [title](link): description