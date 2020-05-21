In this assignment we will use facial image data to produce Eigenface, Fisherface and Laplacianface visualizations. We will supplement the face dataset with ten images of actor Owen Wilson, and use both PCA and LDA along the way.

## PCA

What is PCA? Principal component analysis seeks to reduce large datasets of high-dimension data to fewer, more digestible dimensions, while minimizing the data loss. As we have seen with previous assignments in Computer Vision, extracting features from image data results in very large vectors and matrices. PCA is essentially a linear algebra technique in which we search for the essential eigenvectors of a vector space encompassing the dataset. These eigenvectors will depend on the contents of our data. In our case, we are performing a PCA on the face image data, and all human faces share a similar, most basic geometry. Therefore, regardless of the variety of faces contained within our dataset, we can anticipate some base-level similarity between all of these images. PCA's goal is to find that vector of similarity. The dimensions are boiled down to the most basic axes that provide the most variance between data items in a dataset.

## LDA

Linear discriminant analysis, on the other hand, uses the data's labels to reduce the dimensionality in a different way: minimize the axes while also enabling the greatest distinction between classes in the data. By reducing the dimensions of the extracted face features, while also maximizing the distance between the class labels, we can reduce the computation required to identify and classify an untested input image.

## Preprocess the images

First we need to preprocess the ten new images for our dataset. In the code below, we scan through the new 10 images to add to our dataset, convert them to greyscale, resize them, and normalize their dynamic range as floats between [0,1].

![](https://github.com/ajwkc/CS5582-CV/blob/master/wiki/301.png)

The Eigenface model is in line with PCA, trying to maximize the variance between each face in the set. But the Fisherface model seeks to put maximum variance between the face classes themselves.