# DL-ICP2

## 1.using the history object in the source code, plot the loss and accuracy for both training data and validation data. 

* Scale the data and change the labels from integer to one-hot encoding

* Create a network using the hidden layers 

* Evaluate the model to get the loss and accuracy

![](https://user-images.githubusercontent.com/60241219/87116074-87c5cb80-c23a-11ea-8a70-f9ee455c607e.PNG)

* Using the history object get the accuracy of both train and validation data

* Using the history object get the loss of both the train and validation data 

* Plot the above data using matplotlib

![](https://user-images.githubusercontent.com/60241219/87116065-86949e80-c23a-11ea-9f13-7b46708118f7.PNG)

![](https://user-images.githubusercontent.com/60241219/87116066-86949e80-c23a-11ea-82b1-286fea384e66.PNG)


## 2.plot one of the images in the test data, and then do inferencing to check what isthe prediction of the model on that single image in the test data

* Select and image index to be displayed

* Display it using imshow() giving image index as parameter

* Apply inference on the model and display the image again.

* Get the predicted value with pred.argmax()

![](https://user-images.githubusercontent.com/60241219/87116067-86949e80-c23a-11ea-960a-3178e32a3067.PNG)

![](https://user-images.githubusercontent.com/60241219/87116068-872d3500-c23a-11ea-8696-7292210d1ecc.PNG)

## 3.We had used 2 hidden layers and Relu activation. Try to change the number of hidden layer and the activation to tanh or sigmoid and see what happens

* Change the hidden layers Activation to sigmoid and calculate the accuracy

* There is a decrease in the value of loss calcuated.

![](https://user-images.githubusercontent.com/60241219/87116069-872d3500-c23a-11ea-9081-766f5ab0ba29.PNG)

![](https://user-images.githubusercontent.com/60241219/87116071-872d3500-c23a-11ea-812c-3ae5c15d7b72.PNG)

## 4.Run the same code without scaling the images, how the accuracy changes?

* Checking the accuracy changes by not scaling the data before applying the model and predicting the values

* The accuracy has decreased and the loss has increased when we not scale the data

![](https://user-images.githubusercontent.com/60241219/87116072-872d3500-c23a-11ea-890d-30aec4c614bc.PNG)

![](https://user-images.githubusercontent.com/60241219/87116073-872d3500-c23a-11ea-8408-6dcb869f7c13.PNG)



