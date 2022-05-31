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
In this method section the follow three aspects are described: our chosen network YoloV4, training using the tiled technique and finally training tactic using blurred golf balls is described.

###YoloV4 (Darknet)
Starting of this project we had to choose a neural network in order to create a detection method that would be most suitable for detecting golf balls on a driving range. During starting phase of this project we have examined the following networks: ResNet-50, ResNet-18, RefineDet, SNIPER and the Darknet (YoloV4) network because ... REASONS + SOURCE HERE

Eventually the Darknet (YoloV4) network was choosen beccause of the following reasons
1. Easy Google Colab Intergration
Training a network as a student is often a challenge since oftentimes you have limited computational power at your disposal. This is where Google Colab comes in handy since they allow users to make use of their GPU's for free (albeit for a limited continuous time of serveral hours per run of your training). When selecting a network for this project, an easy to integrate network was preferred by us.

2. A lot of community support/engagement
When using neural networks there are a lot of factors that may form timing consuming challenges, examples include:
* The network being build using different -possible more unfamiliar - programming languages such as Caffe or C++.
* Limitted reproduction possibilities or explanation on how to train the network, save the weights or what format of labels to use
* Other unforseen errors

Reasons like these made us also take into account the amount of community support/engagement. In this area Darknet (YoloV4) realy stood out and we where able to find the following great blog post: SOURSE HERE 

In short we made the YoloV4 network train and work by taking the following steps:
1. 



## Results



## Conclusion



## Discussion


