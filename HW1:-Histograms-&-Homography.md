# Problem 1: Histograms

In this problem, I will create HSV histograms from images in the CIFAR-10 dataset. I use the following modules: `csv` to read the image labels, `cv2` (OpenCV) for image processing, `scipy` for nearest-neighbor searching and Kullback-Leibler divergence, `numpy` for handling arrays and `matplotlib` for data visualizations.

At the start of the script, 100 images from each of the 10 labels are processed and converted from BRG (OpenCV's default color space, for dated reasons) to HSV.

The first function is `get_hist`, which takes in an image and returns a 14-bin histogram. The histogram contains 8 bins for hue value pixel counts, 4 bins for saturation, and 2 bins for value. These three individual arrays are concatenated and flattened to form a single vector.

`plot_hist` simply plots a bar graph of an images histogram and its 14 bins.

`get_dist` calculates both the Euclidian distance separating two image vectors, and their Kullback-Leibler divergence. KL divergence essentially determines how much the histograms, when interpreted as probability distributions, overlap.

`nearest_match` determines the image whose histogram vector is nearest to the input image. Instead of employing brute force, checking each distance manually, the function makes use of a k-d tree and queries the tree for the image's nearest neighbor.

`ten_matches` finds the 10 nearest neighbors of a sample image, and displays the images in a grid.