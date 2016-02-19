# CIFAR 10 classification

Project for the Neural Networks course.

> An ultimate goal of the course project is to develop an automatic classifier based on machine learning techniques that is able to distinguish between 10 types of images available at the CIFAR-10 dataset: https://www.cs.toronto.edu/~kriz/cifar.html

> The dataset consists of 32x32 color images of different animals and vehicles compressed to a single file. Every such image contains exactly one object in the foreground and is assigned a label, e.g. “cat”, “airplane”, or “frog”.

> The data are split into five training batches and one test batch. As a matter of fact, the proposed classificator can only be trained with the training batches. The test batch will be used exclusively for evaluating purpose in order to assure a fair comparison. _[(link)](https://sites.google.com/a/cs.uni.wroc.pl/jch/teaching/neuralnetworks15/projectassignment)_

### Result: 82.24%

### [Code](https://github.com/koratel/nn_cifar10/blob/master/cifar10-convolutions.ipynb)

### [Test results](https://raw.githubusercontent.com/koratel/nn_cifar10/master/test_results.txt)


I adapted the code from the [MNIST convolutions example](https://sites.google.com/a/cs.uni.wroc.pl/jch/teaching/neuralnetworks15/materialsforlectures710/10-convolutions.ipynb). Increasing number of filters and adding two more fully connected layers proved sufficient for passing minimum requirements. After adjusting parameters, I achieved 75.43% accuracy on test data. The network were able to reach over 99% accuracy on training data, so the general idea was to try to lower variance. First attempt - adding random noise to input, wasn't successfull, but the second one worked really well - instead of adding noise, let's move the pictures randomly by a couple pixels.

### Main improvement - generating synthetic data

To lower variance the training input is "shaken" - each picture from the batch is randomly shifted by up to 4 pixels, independently vertically and horizontally (elements that are shifted beyond the edge are re-introduced on the opposite side). This artificially increases the training set size 81 times and decreases the network's ability to over-fit - it can no longer easily achieve >99% accuracy on the training data. In result the test data accuracy significantly improved from 75.43% to 82.24%.

The downside is increased training time (around 4 times longer), but the improvement in accuracy fully justifies that.


### Architecture

##### Motivation

Convolutional layers are a natural candidate for neural network picture recognition. The idea is to enable the network to detect small characteristic patterns by checking all possible locations on the picture, and that's what the convolutional layers do. Second convolutional layer is also used, so the network can even detect "patterns of patterns". After that, fully connected layers should be able to finish classification.

##### Final structure

Given the possibility to use powerful GPU for computations, I increased numbers of filters in covolution layers up to 50 and 100. I also added two more fully connected layers with 500 and 100 neurons for good measure. The motivation was to build a powerful network that can over-fit and still process training batches reasonably fast, and then find a method to lower variance.

That resulted in the following structure of my neural network:

1. Convolution layer with 50 5x5 filters
2. 2x2 maxpool
3. Convolution layer with 100 5x5 filters
4. 2x2 maxpool
5. Fully connected layer with 500 neurons
6. ReLU
7. Fully connected layer with 500 neurons
8. ReLU
9. Fully connected layer with 100 neurons
10. ReLU
11. Fully connected layer with 10 neurons
12. SoftMax

### Technical details

Generally adapted from the MIST example with minor adjustments. Constants were chosen by checking multiple combinations.

- **Cost function**: negative log likelihood + L2 weight regularization (2e-3*(sum of squares of weights)), constant increased from 1e-3

- **Learning rate**: 2e-2 * K / np.maximum(K, i) where K = 5000, constant increased from 4e-3, K increased from 2000

- **Momentum**: 0.9, not changed

- **Shake function**: each picture from training batch is shifted vertically and horizontally with [numpy.roll](http://docs.scipy.org/doc/numpy-1.10.1/reference/generated/numpy.roll.html) function by a random number of pixels from -4 to 4 inclusive (elements that roll beyond the last position are re-introduced at the beginning). The result is artificial increase of training set size 81 times and significant improvement in accuracy on validation data.

- **Training batch size**: 25, not changed

- **Choosing the best network**: After each epoch, validation error is calculated. If it is lower than previous best score, maximum number of epochs to run is increased up to 1.5 * current epoch. After this procedure ends, the parameters which achieved the best validation score are chosen and the test score is calculated using them.

### Conclusions

Achieved score is quite good given the relatively straightforward network architecture and regularization methods. I'm especially satisfied with significant accuracy improvement achieved with very simple and easy to implement idea of generating synthetic data by shifting images.

Possible additional improvements could include adding dropout and using methods to speed up training.