# Purpose of the model
The purpose of the model, in the overall project, is to be used to identify the user's hand-drawn digit. This is achieved by first training the model against the MNIST dataset.

# Training the model
To train the model, I adapted code from video lectures done by our lecturer, [Ian McLoughlin](https://github.com/ianmcloughlin) and from various sources such as [here](https://towardsdatascience.com/image-classification-in-10-minutes-with-mnist-dataset-54c35b77a38d) and [here](https://machinelearningmastery.com/how-to-develop-a-convolutional-neural-network-from-scratch-for-mnist-handwritten-digit-classification/).

## Keras
For the training of the module itself, only one module was required: [Keras](https://keras.io/).

Keras is a high-level neural networks API, written in Python and capable of running on top of TensorFlow, CNTK, or Theano. It was developed with a focus on enabling fast experimentation. 

From this module, we import several different sub-modules. The following sub-modules are used to aid in the training of the model:
* [Datasets](https://keras.io/datasets/) - Contains built-in datasets for Keras. The datasets that are built-in are as follows: [boston_housing](https://www.tensorflow.org/api_docs/python/tf/keras/datasets/boston_housing), [cifar10](https://www.tensorflow.org/api_docs/python/tf/keras/datasets/cifar10), [cifar100](https://www.tensorflow.org/api_docs/python/tf/keras/datasets/cifar100), [fashion_mnist](https://www.tensorflow.org/api_docs/python/tf/keras/datasets/fashion_mnist), [imdb](https://www.tensorflow.org/api_docs/python/tf/keras/datasets/imdb), [mnist](https://www.tensorflow.org/api_docs/python/tf/keras/datasets/mnist), and [reuters](https://www.tensorflow.org/api_docs/python/tf/keras/datasets/reuters). For this project, we will only be concerning ourselves with the MNIST dataset.
* [Models](https://keras.io/models/about-keras-models/) - There are two main types of models available in Keras: the [Sequential](https://keras.io/models/sequential/) model, and the [Model class used with the functional API](https://keras.io/models/model/).
* [Layers](https://keras.io/layers/about-keras-layers/) - Keras layers are the fundamental building block of keras models.
* [Backend](https://keras.io/backend/) - Keras is a model-level library, providing high-level building blocks for developing deep learning models. It does not handle low-level operations such as tensor products, convolutions and so on itself. Instead, it relies on a specialized, well optimized tensor manipulation library to do so, serving as the "backend engine" of Keras.

## General Model Flow
To view 'visualizations' of the significant steps of the model, please view the [Jupyter Notebook](https://github.com/kevinniland97/Recognition-of-hand-written-digits-using-the-MNIST-dataset/blob/master/model.ipynb) of the model, which also contains information and explanations regarding various operations performed in the model. The general flow of the model is as follows:

* Load the dataset directly from the Tensorflow and Keras API.
* Create a sequential model and add the layers. 
* Train the created model against the dataset and save the weights to a h5 file.

