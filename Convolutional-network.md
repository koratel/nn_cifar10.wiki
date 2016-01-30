### [Notebook](https://github.com/koratel/nn_cifar10/blob/master/cifar10-convolutions.ipynb)

I adapted the code from the [MNIST convolutions example](https://sites.google.com/a/cs.uni.wroc.pl/jch/teaching/neuralnetworks15/materialsforlectures710/10-convolutions.ipynb). Increasing number of filters and adding two more fully connected layers proved sufficient for passing minimum requirements. After adjusting parameters, I achieved 75.43% accuracy on test data.

### Architecture

My neural network consists of the following layers:

1. Convolution with 50 5x5 filters
2. 2x2 maxpool
3. Convolution with 100 5x5 filters
4. 2x2 maxpool
5. Fully connected with 500 neurons
6. ReLU
7. Fully connected with 500 neurons
8. ReLU
9. Fully connected with 100 neurons
10. ReLU
11. Fully connected with 10 neurons
12. SoftMax



### Parameters adjustments

After checking multiple combinations, these adjustments achieved the best results:

- Weight decay constant multiplicator increased to 2e-3 from 1e-3

- Learning rate constant multiplicator increased to 2e-2 from 4e-3

### Ideas for improvement

The network is able to reach over 99% accuracy on training data, so the natural idea is to try to lower variance.

I plan to check if adding noise to training data can improve results.
