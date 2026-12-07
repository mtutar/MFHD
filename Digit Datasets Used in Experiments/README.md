DIDA Database

The historical handwritten digit database DIDA was created by cropping 250,000 total digits from 75,000 different document images. It contains digits in various fonts, sizes, orientations, and widths. The database has 252,860 examples of handwritten digits in 10 different classes from 0 to 9. The images are neither normalized in size nor denoised or cleaned. Therefore, in our experiments, the DIDA database was normalized to a size of 28x28 pixels, like the datasets from MNIST and MFHD; in this way, comparison of the results became possible. We divided the dataset into training and testing parts of 80\% (202,293 images) and 20\% (50,567 images), respectively.

read more... https://www.sciencedirect.com/science/article/pii/S2214579620300502

MNIST Dataset

The modified NIST (MNIST) dataset consists of a subset of the NIST dataset, which includes 60,000 training images (from SD-3 part) and 10,000 test images (5,000 from SD-1 and 5,000 from SD-3 part). The original two-level images are normalized to a 20x20 pixel field while maintaining the aspect ratio, which later has gray levels due to the anti-aliasing technique (image interpolation). The normalized image center is calculated and placed in the center of a 28x28 field. The MNIST dataset has become a reference dataset for handwritten digit recognition studies. In our experiments, we used the MNIST dataset in the same way.

read more... https://ieeexplore.ieee.org/abstract/document/726791

USPS Database

The USPS database consists of cropped images of handwritten zip codes. The grayscale images are 16x16 pixels, and we normalized them to 28x28 pixels to compare the results obtained with the MNIST and MHFD-D datasets. The dataset includes 9,298 images, divided into 7,291 for training and 2,007 for testing.

read more... https://ieeexplore.ieee.org/abstract/document/291440

