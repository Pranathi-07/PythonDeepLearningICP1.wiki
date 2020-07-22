# DL_ICP5

## 1.Save the model and use the saved model to predict on new text data

* Using the given source code we need to save the model

* Given source code with the sequential model

![](https://user-images.githubusercontent.com/60241219/88225914-eb83c780-cc30-11ea-9864-22185713d71e.PNG)

* we have saved the model into a json file and weights into a file 

* To retrieve the model we imported a method called import_from_json from keras 

![](https://user-images.githubusercontent.com/60241219/88225917-ec1c5e00-cc30-11ea-93f6-4866cc3c7ef1.PNG)

* To predict the data we have taken a sample tweet or text 

* Vectorize the data and apply padding to the data 

* Predict the data using the loaded model and see if the result is positive or negative

* In this case we have the predicted tweet as positive 

![](https://user-images.githubusercontent.com/60241219/88225918-ec1c5e00-cc30-11ea-8d32-ead0d03c86aa.PNG)

## 2.Apply GridSearchCV on the source code provided in the class

Instantiate the keras classifier and pass the model function we created as the building model

Initialize the batchsize and epochs

Pass the above elements to the classifiers of the GridSearchCV

The best fit result is given below

![](https://user-images.githubusercontent.com/60241219/88225912-eaeb3100-cc30-11ea-8571-1ab577a1f916.PNG)

## 3.Apply the code on spamdata set availablein thesourcecode (text classification on the spam.csvdata set)

We apply the  spam data set as the data to the above source code and check the scores

![](https://user-images.githubusercontent.com/60241219/88225913-eb83c780-cc30-11ea-97f0-6965026bddd6.PNG)

![](https://user-images.githubusercontent.com/60241219/88225914-eb83c780-cc30-11ea-9864-22185713d71e.PNG)









