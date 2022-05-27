# Table of Contents
1. Abstract
2. Introduction
3. Method
4. Results 
5. Conclusion
6. Discussion 

## Abstract
In this project we research methods for detecting as many golf balls as possible. The challange here is that golf balls up front will be larger and more easy to detect for a computer vision algorithm whereas the golf balls more far away and thus smaller are much harder to detect for these algorithms. 
In this project research has been done on various way to improve to prediction of golf balls on a driving range. AANNVULLEN...


## Introduction
In this project the aim is to detect - as many as possible - golf balls an a driving range. This task introduces the main challenge of the algorithm having to detect large but also very small sized golf balls. The Deep Learning algorithm we use in this project is YoloV4 (based on the darknet network), this algorithm is chosen because it's relatively fast, has high performance and is easy to use thanks to a lot of comminuty engagement surrounding this YoloV4 algorithm. 

To tackle the challenge described above, we focus on adjusting the training dataset in order to improve the detection results. Adjusting the training dataset is done in two different ways:
1) Filtering out the golf balls with large bounding boxes from the original training dataset and blurr those large sized golf balls since golf balls located at long distances on the driving range are blurry as well. This way a new dataset is constructed containing only blurred golf balls, this dataset is then trained.
2) Filter out the golf balls with small bounding boxes from the original training dataset and tiling those images (cutting those image up into small smaller images). The ideas behind this is that training on only those tiled and thus very small images will increase the networks ability to detect the small golf balls located at long distances on the driving range since those are small as well.

At the end, results in testing performance are compared between the orginial (Open Image V6 dataset), the blurred golf ball version of this dataset and the tiled version of the original dataset. The results show .... performance AANVULLEN ...


## Method



## Results



## Conclusion



## Discussion


