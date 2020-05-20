In this assignment, we are extracting the features from images using three methods: histogram of oriented gradients (HOG), scale-invariant feature transformation (SIFT), and DenseSIFT or, in my implementation, DAISY. Each of these extraction methods produces a vector or matrix representation of the image, which may then be compared with other image results to measure image similarity.

## HOG

HOG, or histogram of oriented gradients, is a useful way for detecting edges and corners in an image. HOG divides an image up into a grid, and then determines the measurable gradients within every window. The gradients are assembled, and a dominant gradient is computed. A HOG image will have the gradient lines shifted 90 degrees so that they become parallel with the edges of the image.

## SIFT

SIFT is a similar approach to extracting image features, except that the histograms are calculated individually around each keypoint. The result is a more robust collection of image features.

## DSIFT

DenseSIFT is a scale-invariant version of SIFT, and purportedly runs faster. Instead of using DSIFT, I implemented a similar technique known as DAISY.

![](https://github.com/ajwkc/CS5582-CV/blob/master/wiki/201.png)

The first part of my code consists in extracting the features. This function allows a user to apply the extraction method of their choice to an image, and receive the desired features.

![](https://github.com/ajwkc/CS5582-CV/blob/master/wiki/202.png)

This function calculates the vector distance, or similarity, between two features. The greater the distance, the less similar the images are. Images of the same subject that are taken from different points of view should demonstrate a low distance, in that they will share a good majority of the same features.

![](https://github.com/ajwkc/CS5582-CV/blob/master/wiki/203.png)

In this segment of code I am obtaining the features for all of the images in the "matching-pair" dataset and the "non-matching-pair" dataset, to keep them separate. The filesystem is walked through and extracts the features separately.