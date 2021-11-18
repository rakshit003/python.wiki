# What is Neural Network?
A neural network is a computational model inspired by the biological neural network that processes information in the human brain. A neural network consists of a set of artificial neurons organized in layers (input, hidden, and output). These artificial neurons are connected by synapses that are just weighted values.

## What are the Building Blocks?
An artificial neuron is a computing element with a specific mathematical operation. A neuron takes its input (boolean or real) and, after applying the pre-defined operation on the input, passes the result through an activation function to the other neurons. The activation function is the part of each node that turns a linear function into a non-linear function. Basically, it decides whether a neuron should fire or not. The activation function can be different mathematical functions such as Step, Sigmoid, and ReLU.

![](https://miro.medium.com/max/1000/1*V7HdNZjnipAlufVI8S2MkA.png)

## Training Neural Network
Training a neural network refers to a process that calculates (or, finds) the weights in the network to minimize the objective function (or, loss function). You can think of weights in the neural network as parameters in a polynomial function such as ax^2+b*x+c with two main differences. The neural network is a polynomial function with a high degree and potentially nonlinear performance. Here, a high degree means the number of parameters can exceed millions when needed

## What is Deep Learning?
Deep learning is a series of machine learning methods based on special architectures of deep neural networks (neural networks with many hidden layers) that can conduct both feature extraction and classification in unison and with little human effort. The special architectures are more advanced than layers in neural networks that are simply fully connected. The special architectures are mostly built upon a concept named “capsule”. A capsule is a group of neurons in each layer that do a lot of internal computation and output a compact result representing a property of data such as Convolution. You can read more about the Convolutional Neural Network

**Deep learning can be a good choice when the search space is drastically vast**, like playing a game like go or chess.
**Deep learning can be a good choice when is not feasible to determine a useful feature set**

## What is Convolutional Neural Network?
A convolutional neural network (or, CNN) is a class of deep learning architectures commonly used to analyze images such as image classification, object detection, and video action recognition. In general, the convolutional neural network is designed to be used with any data that has some spatial invariance in its structure such as face or speech recognition. Spatial-invariance means that, for example, a cat ear in the top left of the image has the same features as a cat ear in the bottom right of the image. CNNs are built upon two main building blocks described below.
### Convolution — CNNs are spatially invariant since they are built upon the convolution operator. Convolution is a mathematical operation that does the integral of the product of two functions (signals), with one of the signals flipped (if needed). In the past, convolution operators have been used, for example, to compute the correlation between two signals or find patterns in signals. This operator functions well for feature extraction in visual data. Much of the progress made in computer vision over the past few years is due in part to convolutional neural networks.
### Pooling — Another building block in CNNs is a pooling layer. Its function is to progressively reduce the spatial size of the data to reduce the network size and the algorithm sensitivity to the precise position of the feature in the input. The network size translates to the number of weights that must be calculated during the training phase.
You sometimes also need to add extra pixels with pixel_intensity=0 around the boundary of the input images to increase the effective size. That helps to keep image size fixed after applying convolutional layers. This process is called padding.

There are various algorithms to train a neural network, and backward propagation (backpropagation) is one of them. In short, backpropagation is an algorithm that uses the gradient descent technique to calculate weights in a neural network during the training stage. In this method, the errors of outputs in comparison to the desired values are computed and proportionally (i.e., based on the current weights) propagated in a backward direction to update the network weights. The network weights are iteratively updated based on a learning rate until convergence.
