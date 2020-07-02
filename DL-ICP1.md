# DL-ICP1

## 1.Use the use case in the class:

## a.Add moreDense layersto the existing code and check howthe accuracy changes.

* Load the dataset using pandas

* Split the data into train and test using train_test_split() method

* Create a Sequential model by creating a classifier for sequential()

* Add the hidden and output layers to classifier

* Compile the classifier to define the loss function, the optimizer and the metrics.

* Fit the data into model using the classifier 

* Get the summary and Evaluate the model by applying summary() and evaluate()

![](https://user-images.githubusercontent.com/60241219/86407645-0a6aeb80-bc7b-11ea-9394-a2e7b22a2893.PNG)

## 2.Change the data source to Breast Cancer dataset  available in the source folder and make required changes

* Load the dataset using pandas

* slice the data into x and y

* Fit label encoder and return encoded labels

* Split the data into train and test using train_test_split() method

* Create a Sequential model by creating a classifier for sequential()

* Add the hidden and output layers to classifier

* Compile the classifier to define the loss function, the optimizer and the metrics.

* Fit the data into model using the classifier 

* Get the summary and Evaluate the model by applying summary() and evaluate()

![](https://user-images.githubusercontent.com/60241219/86407642-09d25500-bc7b-11ea-86a1-584a70079bf9.PNG)

## 3.Normalize the data before feeding the data to the model and check how the normalization change your accuracy

* Create a classifier for StandardScaler() to normalize the data

* Fit transform the data

* Create a Sequential model by creating a classifier for sequential()

* Add the hidden and output layers to classifier

* Compile the classifier to define the loss function, the optimizer and the metrics.

* Fit the data into model using the classifier 

* Get the summary and Evaluate the model by applying summary() and evaluate()

![](https://user-images.githubusercontent.com/60241219/86407643-09d25500-bc7b-11ea-8213-f8d0a797b316.PNG)

Below are the evaluated scores before and after normalization

![](https://user-images.githubusercontent.com/60241219/86407644-09d25500-bc7b-11ea-8677-00b6b3ee8b4b.PNG)

