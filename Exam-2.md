# Part 2

## Text classification on the 20news_group datasetusing LSTM model.

* Import the required libraries

* Get the train and test data from fetch_20newsgroups dataset

![](https://user-images.githubusercontent.com/60241219/88872274-6d4e9480-d1df-11ea-82d8-34c2ec648856.PNG)

* Tokenize the sentences into 10000 words and Updating internal vocabulary based on a list of texts

* Transforming each text in texts to a sequence of integers

* Getting the unique words using word_index of tokenizer and truncating the sentences using pad_sequences()

* Converting the data into Categorical data and check the shape of both the data

* Split the data into test and train data

![](https://user-images.githubusercontent.com/60241219/88872275-6d4e9480-d1df-11ea-95ed-bd8a1e64f3e5.PNG)

* Create a LSTM model and check the summary of the model

* Check if the Train and test data shape are compatible with the model

![](https://user-images.githubusercontent.com/60241219/88872276-6d4e9480-d1df-11ea-8397-3f35ffa1403a.PNG)

If not Reshape the data using numpy and create the history object for the model using the validation data 

![](https://user-images.githubusercontent.com/60241219/88872279-6de72b00-d1df-11ea-9dd9-c5f63ff375b2.PNG)

After we train the model evaluate the model to get the loss and accuracy 

![](https://user-images.githubusercontent.com/60241219/88872280-6de72b00-d1df-11ea-86e6-17d5c6970bc4.PNG)

### Including Embedding layer in the design model

* Split the cleaned data into test and train data

* Create a model including the Embedded layer with embedding_length as 64 and check for the summary of the model

![](https://user-images.githubusercontent.com/60241219/88872281-6de72b00-d1df-11ea-9ce7-1f60851c29b3.PNG)

Train the model using the validation data with test and train data

![](https://user-images.githubusercontent.com/60241219/88872271-6cb5fe00-d1df-11ea-98d1-409a48a73b6a.PNG)

After we train the model use the model to evaluate and get the loss and accuracy after adding the embedding layer

![](https://user-images.githubusercontent.com/60241219/88872272-6d4e9480-d1df-11ea-8f52-8bf2b281e0e0.PNG)

Comparing we see raise in both loss and accuracy when added an embedding layer

### Plotting the Loss curve

* Import Matplotlib to plot the loss 

* Use the history object of the model to plot the loss curve after adding the embedding layer
![](https://user-images.githubusercontent.com/60241219/88872273-6d4e9480-d1df-11ea-8b34-dd8dadb44a5c.PNG)