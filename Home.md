# CIFAR-10 classification

> An ultimate goal of the course project is to develop an automatic classifier based on machine learning techniques that is able to distinguish between 10 types of images available at the CIFAR-10 dataset: https://www.cs.toronto.edu/~kriz/cifar.html

> The dataset consists of 32x32 color images of different animals and vehicles compressed to a single file. Every such image contains exactly one object in the foreground and is assigned a label, e.g. “cat”, “airplane”, or “frog”.

> The data are split into five training batches and one test batch. As a matter of fact, the proposed classificator can only be trained with the training batches. The test batch will be used exclusively for evaluating purpose in order to assure a fair comparison. _[(link)](https://sites.google.com/a/cs.uni.wroc.pl/jch/teaching/neuralnetworks15/projectassignment)_

### Main result:

### [1. Basic convolutional network](https://github.com/koratel/nn_cifar10/wiki/Convolutional-network)
I adapted the code from the [MNIST convolutions example](https://sites.google.com/a/cs.uni.wroc.pl/jch/teaching/neuralnetworks15/materialsforlectures710/10-convolutions.ipynb). After adjusting architecture and parameters, I achieved 75.43% accuracy on test data. Generating synthetic data improved that to **82.18%**.


***

##### Less succesfull approaches:

### [2. SVM classification](https://github.com/koratel/nn_cifar10/wiki/SVM)
I'm trying to reproduce results from [suggested paper](http://ai.stanford.edu/~ang/papers/nipsdlufl10-AnalysisSingleLayerUnsupervisedFeatureLearning.pdf). Current results are around 66% test accuracy.


### [3. Combining both approaches](https://github.com/koratel/nn_cifar10/wiki/Combined-approach)
The idea is to take mapped data used for SVM classification and train a standard neural network with fully connected layers. As reported in the paper, Linear SVM can achieve over 75% accuracy on mapped data, so neural network might do even better. First results are not very succesfull - ~60% accuracy.