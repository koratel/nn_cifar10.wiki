### [Notebook](https://github.com/koratel/nn_cifar10/blob/master/cifar10-convolutions.ipynb)

I adapted the code from the [MNIST convolutions example](https://sites.google.com/a/cs.uni.wroc.pl/jch/teaching/neuralnetworks15/materialsforlectures710/10-convolutions.ipynb). Increasing number of filters and adding two more fully connected layers proved sufficient for passing minimum requirements. After adjusting parameters, I achieved 75.43% accuracy on test data. The network were able to reach over 99% accuracy on training data, so the general idea was to try to lower variance. First attempt - adding random noise to input, wasn't successfull, but the second one worked really well - instead of adding noise, let's move the pictures randomly by a couple pixels.

### Main improvement - generating synthetic data

To lower variance the training input is "shaken" - each picture from the batch is randomly rolled by -4 to 4 pixels up and down independently (elements that roll beyond the last position are re-introduced at the beginning). This artificially increases the training set size 64 times and decreases the network's ability to over-fit - it can no longer easily achieve >99% accuracy on training data. In result the test data accuracy significantly improved from 75.43% to 82.18%.

The downside is increased training time (around 4 times longer), but the improvement in accuracy fully justifies that.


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

After 100 epochs learning rate is pretty small. Adding lower bound for it might speed up learning.
