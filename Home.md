# Welcome to the FlowerPetals_LJMU wiki!
To carry out the proposed method to determine petals number along with the flower classification the following dataset is used.
Oxford-102 dataset contains 8,189 images consisting of 102 flower categories. The flowers are commonly occurring in the United Kingdom. Each category has between 40 and 258 images.
## Data Understanding
A MATLAB file imagelabels.mat contains labels of the images. From this file the number of images for each label have been found out. The Label list comprises label id and number of images for that label.
oxford102_flower_dataset_labels.txt contains flower names against the label ids. A dataset has been generated from this file for extracting flower names or its label.
The following functions have been created to understand the relationship between labels, label name, image name and their index so that images can be fetched easily.

## Dataset usage 
There are two ways oxford 102 flower dataset is used. 
In the beginning, all the flower images have been kept under a single folder named “jpg”. Each flower image has a unique name. This dataset is used to perform petals calculation for the methods in the section 3.1.2 and 3.1.3. 
## Train, Test Images 
In the second way, the oxford dataset is divided into three parts, train, test and valid. In the train folder total 6552 images are kept according to different classes as subfolder names. In the test folder total 818 images are kept for validation purpose.
Flowers for Petals calculation 
There is one more folder created to keep distinguished images specifically to be used for petals count as described in section 3.1.4.
## Data Cleaning
The description for each image from the image id associated to the physical image has been extracted. These image ids used to find the label of that image. Training and testing image dictionary have been created where images are loaded by their ids. There is no specific cleaning has not been performed. But for the calculation of petals count in the hue based image segmentation method, flower images have been chosen carefully. From each of the categories flower images which contain one single significantly visible flower has been considered for the petals count calculation.