# Problem 1: Histograms

[main01.py](https://github.com/ajwkc/CS5582-CV/blob/master/HW1/main01.py)

In this problem, I will create HSV histograms from images in the CIFAR-10 dataset. I use the following modules: `csv` to read the image labels, `cv2` (OpenCV) for image processing, `scipy` for nearest-neighbor searching and Kullback-Leibler divergence, `numpy` for handling arrays and `matplotlib` for data visualizations.

![Modules](https://github.com/ajwkc/CS5582-CV/blob/master/wiki/102.png)


The first function is `get_hist`, which takes in an image and returns a 14-bin histogram. The histogram contains 8 bins for hue value pixel counts, 4 bins for saturation, and 2 bins for value. These three individual arrays are concatenated and flattened to form a single vector.

![get_hist](https://github.com/ajwkc/CS5582-CV/blob/master/wiki/107.png)

`plot_hist` simply plots a bar graph of an images histogram and its 14 bins.

![plot_hist](https://github.com/ajwkc/CS5582-CV/blob/master/wiki/103.png)

`get_dist` calculates both the Euclidian distance separating two image vectors, and their Kullback-Leibler divergence. KL divergence essentially determines how much the histograms, when interpreted as probability distributions, overlap.

![get_dist](https://github.com/ajwkc/CS5582-CV/blob/master/wiki/104.png)

`nearest_match` determines the image whose histogram vector is nearest to the input image. Instead of employing brute force, checking each distance manually, the function makes use of a k-d tree and queries the tree for the image's nearest neighbor.

![nearest_match](https://github.com/ajwkc/CS5582-CV/blob/master/wiki/106.png)

`ten_matches` finds the 10 nearest neighbors of a sample image, and displays the images in a grid.

![ten_matches](https://github.com/ajwkc/CS5582-CV/blob/master/wiki/105.png)

Here is a histogram bar graph produced after calling `plot_hist` using 55.png from the CIFAR dataset. The hue, saturation, and value bins are indicated on the x-axis.

![55 hist](https://github.com/ajwkc/CS5582-CV/blob/master/wiki/108.png)

When `get_dist` is called on images 15.png and 60.png, the output is shown:

![get_hist output](https://github.com/ajwkc/CS5582-CV/blob/master/wiki/109.png)

At the start of the script, 100 images from each of the 10 labels are extracted from the dataset, and their paths are put into a list. Then, each image is processed and converted from BRG (OpenCV's default color space, for dated reasons) to HSV. The result is a list of image vectors with their accompanying label.

In addition, a "vector average" is calculated, in which all of the histograms of a particular label are averaged together.

![Open the csv](https://github.com/ajwkc/CS5582-CV/blob/master/wiki/101.png)

![Vector lists](https://github.com/ajwkc/CS5582-CV/blob/master/wiki/110.png)

Here is the output of calling `ten_matches` on 107.png. The entire vector list, not the averages, is queried as a kd-tree and the 10 nearest neighbors are displayed.

![10 matches](https://github.com/ajwkc/CS5582-CV/blob/master/wiki/111.png)

# Problem 2: Homography

[main02.py](https://github.com/ajwkc/CS5582-CV/blob/master/HW1/main02.py)

In computer vision, homography is a perspective transformation, or viewing a subject from more than one viewpoint. Mathematically, every point of an image is mapped to another point through a homographic transformation.

Here we will compute the homographic transformation from one image of a textbook to another. Specifically, we will first compute SIFT points for both images, find matching pairs of points, and calculate the eight necessary parameters of the homography matrix H.

The modules necessary for computing homography are `cv2`, `numpy` and `matplotlib`. In the script, both images are read and converted to grayscale. Our SIFT object is created, the images are passed in, and in return we receive their keypoints and their 128-dimension descriptor vectors.

![](https://github.com/ajwkc/CS5582-CV/blob/master/wiki/112.png)

Here we are loading the two images to compare. We initiate the SIFT detector, and obtain the keypoints and descriptions from both images. We also initiate a kd-tree to go through our points and select the best matches.

![](https://github.com/ajwkc/CS5582-CV/blob/master/wiki/113.png)

Next we use the valid points to match them together and calculate the homographic transformation from one photo to the other.

![](https://github.com/ajwkc/CS5582-CV/blob/master/wiki/114.png)

Finally, we display the images side by side, as well as the corresponding pairs of SIFT points.

![](https://github.com/ajwkc/CS5582-CV/blob/master/wiki/115.png)

![](https://github.com/ajwkc/CS5582-CV/blob/master/wiki/116.png)