# DL_ICP3

## 1.In the code provided,there are three mistake which stop the code to get run successfully; find those mistakes and explain why they need to be corrected to be able to get the code run

The Three mistakes which stop the code from successfully running are:

* The input_dim is not initialized or declared,It is declared as input_dim=np.prod(X_train.shape[1:])

* For positive, negative and unsupported classes there should be 3 int the output layers

* When we have three classes softmax works efficiently thank the sigmoid activation

These changes are made and code to run successfully

**CODE and OUTPUT**

![](https://user-images.githubusercontent.com/60241219/87592966-545ac500-c6b0-11ea-8102-82bc0e29c2fb.PNG)

![](https://user-images.githubusercontent.com/60241219/87592967-545ac500-c6b0-11ea-92d8-2747b1277d1d.PNG)

![](https://user-images.githubusercontent.com/60241219/87592968-54f35b80-c6b0-11ea-8c24-2a61e7347117.PNG)

## 2.Add embedding layer to the model, did you experience any improvement

* We first fit transform the data using labelencoder

* import the pad_sequences to get the pad_docs using the function 

* An emdedding layer is added with vocab_size and input_length(Maximum length of words)

![](https://user-images.githubusercontent.com/60241219/87592970-54f35b80-c6b0-11ea-8a16-d46d19d08a69.PNG)


## 3.Apply the codeon 20_newsgroup data set we worked in the previous classes

we have applied the the abovecode on the data with fetch_20newsgroups

Split the data into test and train data to apply the model and the activation layers on the data

**CODE and OUPUT**

![](https://user-images.githubusercontent.com/60241219/87592971-54f35b80-c6b0-11ea-9997-ebb8069757d7.PNG)

# Bonus question

## 1.Plot the loss and accuracy using history object

Using the history object "history1" after adding the embedding layers we plot the accuracy and loss for the train and test data.Below is the code to plot the same

![](https://user-images.githubusercontent.com/60241219/87592974-558bf200-c6b0-11ea-8269-7ba6db368f1f.PNG)

**OUTPUT:**

![](https://user-images.githubusercontent.com/60241219/87592975-558bf200-c6b0-11ea-8068-311644d75570.PNG)

## 2.Predict over one sample of data and check what will be the prediction for that

We have predicted the data for fetch_20newsgroups for the index 4

**CODE and OUPUT**

![](https://user-images.githubusercontent.com/60241219/87592972-558bf200-c6b0-11ea-9ab7-8bc0e16094a5.PNG)
