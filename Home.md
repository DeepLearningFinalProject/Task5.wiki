# Task 5 
## **Apply  Autoencoder  on  the Cifar_10 dataset and  then  pass  the  result  of  Autoencoder  to CNN or LSTM or three layers model to classify data**

**a.Repeat the same thing with PCA (apply PCA on the dataset and then pass the result to CNN or LSTM or three layers model)**

**b.Compare the result of both approach**

The CIFAR-10 dataset consists of 60000 32x32 color images in 10 classes, with 6000 images per class. There are 50000 training images and 10000 test images.
"Autoencoding" is a data compression algorithm where the compression and decompression functions are:
1)	Autoencoders are data-specific.
2)	Autoencoders are lossy.
3)	Autoencoders are learned automatically from data examples.

To build an autoencoder, we need three things: an encoding function, a decoding function, and a distance function.

## **Approach:**

•	First, I have defined encoding_dim  and input_dim and found out encoded and decoded values, which represents encoded representation of the input and decoded is the loss reconstruction of the input.Then I mapped an input to its encoded representation and reconstruction

•	Then, created a separate decoder model and autoencoder to reconstruct images and retrieve the last layer of the autoencoder model.

•	Configured our autoencoder model to use a per-pixel binary crossentropy loss, and the Adadelta optimizer.
•	Prepared our input dataset cifar_10, and  performed encoding and decoding on the input image. then, normalized all values between 0 and 1 and flattened the 28x28 images into vectors of size 784.
•	We used a one hot encoding for the class element of each sample, transforming the integer into a 10 element binary vector with a 1 for the index of the class value. We are achieving this with the to_categorical() utility function and fit our dataset into encoder model.

•	Performed Encoded and decoded on some digits from test data and displayed original and reconstructed image by performing autoencoder on a random image from test dataset and evaluated the performance.


•	Created CNN model, CNN model is to train and test, each input image will pass it through a series of convolution layers with filters (Kernals), Pooling, fully connected layers (FC) and apply Softmax function to classify an object with probabilistic values between 0 and 1

•	We build a sequential model and add convolutional layers and max pooling layers to it. We also add dropout layers in between, dropout randomly switches off some neurons in the network which forces the data to find new paths. Therefore, this reduces overfitting. We add dense layers at the end which are used for class prediction and trained it for 5 epochs and complied the model and fitted our dataset into the model and evaluated the model.

•	Applied PCA which tries to preserve the essential parts that have more variation of the data and remove the non-essential parts with fewer variation again created a sequential model and evaluated the performance

## **Code:**
##  
![](https://github.com/DeepLearningFinalProject/Task5/blob/master/Screenshots_P2/1.PNG)
 
 
![](https://github.com/DeepLearningFinalProject/Task5/blob/master/Screenshots_P2/2.PNG)
 
![](https://github.com/DeepLearningFinalProject/Task5/blob/master/Screenshots_P2/3.PNG)
 
![](https://github.com/DeepLearningFinalProject/Task5/blob/master/Screenshots_P2/4.PNG)
 
![](https://github.com/DeepLearningFinalProject/Task5/blob/master/Screenshots_P2/5.PNG)
 
![](https://github.com/DeepLearningFinalProject/Task5/blob/master/Screenshots_P2/6.PNG)

 
![](https://github.com/DeepLearningFinalProject/Task5/blob/master/Screenshots_P2/7.PNG)
 
![](https://github.com/DeepLearningFinalProject/Task5/blob/master/Screenshots_P2/8.PNG)
  
 
## **Output:**

**Original Image:**

![](https://github.com/DeepLearningFinalProject/Task5/blob/master/Screenshots_P2/o1.PNG)
 
**Reconstructed Image:**

 ![](https://github.com/DeepLearningFinalProject/Task5/blob/master/Screenshots_P2/02.PNG)

**Model Accuracy Plot:**

![](https://github.com/DeepLearningFinalProject/Task5/blob/master/Screenshots_P2/o3.PNG)
 
**Model Loss graph:**

![](https://github.com/DeepLearningFinalProject/Task5/blob/master/Screenshots_P2/o4.PNG)


**Accuracy for AutoEncoding + CNN: 18.51%**

![](https://github.com/DeepLearningFinalProject/Task5/blob/master/Screenshots_P2/o5.PNG)
 
**Accuracy for PCA + CNN: 19.50%**

![](https://github.com/DeepLearningFinalProject/Task5/blob/master/Screenshots_P2/o6.PNG) 

## **Result: Accuracy for AutoEncoding + CNN: 18.51%**

##         **Accuracy for PCA + CNN: 19.50%**
