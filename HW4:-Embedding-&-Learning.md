Here is the neural network I have designed for this problem. The dataset is composed of areial shots within 45 different categories (football field, airport, residential, etc.). For this project we will limit the scope to only 15 classes of images. The classes (and Python modules) are shown here:

![](https://github.com/ajwkc/CS5582-CV/blob/master/wiki/401.png)

This is the schematic outline for the neural network we will use:

![](https://github.com/ajwkc/CS5582-CV/blob/master/wiki/406.png)

Before putting our images through the network for training, we must normalize and preprocess them. All images are already of the same size, so we merely need to normalize their dynamic range.

![](https://github.com/ajwkc/CS5582-CV/blob/master/wiki/402.png)

The dataset is divided into two groups: one for training, and one for testing. It is essential to divide the data this way; we must use untrained data to validate the results of our predictive model, otherwise our model will be cheating by using images it has already encountered.

Here we've also included the pretrained VGG16 neural network. It is a network composed of several convolutional layers.

![](https://github.com/ajwkc/CS5582-CV/blob/master/wiki/403.png)

Our classifier must be configured for LogSoftmax because we are making a prediction from a set of classes. Unlike a simple binary classifier, our image must belong to one of 15 classes that the model is aware of.

![](https://github.com/ajwkc/CS5582-CV/blob/master/wiki/404.png)

Here is the training stage of our model. Initially the model has random weights, but at each back propogation stage, the weights are updated in the reverse direction of the loss, in an attempt to fine tune the network's ability to minimize loss and correctly identify the class of the image.

![](https://github.com/ajwkc/CS5582-CV/blob/master/wiki/405.png)

In this stage the model's accuracy is evaluated. Through a series of tests, the model is given a brand new input image, and its prediction is lined up against the image's ground truth label. This way we are able to assess the accuracy of the model.