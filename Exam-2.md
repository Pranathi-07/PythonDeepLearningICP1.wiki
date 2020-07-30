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

# Part 5 

## Applying PCA on the Data

Import the required libraries

![](https://user-images.githubusercontent.com/60241219/88875929-c91d1b80-d1e7-11ea-9144-aaba25089054.PNG)

* Load the train and test data from cifar10 and one hot encode the outputs

* perform a transpose reshape from (3,32,32) to (32,32,3), normalize the data and them reshape them to fit the model

![](https://user-images.githubusercontent.com/60241219/88875930-c9b5b200-d1e7-11ea-8969-6a1a68c2f219.PNG)

Instantiate PCA, apply PCA on the train data and Transform the data using PCA

![](https://user-images.githubusercontent.com/60241219/88875931-c9b5b200-d1e7-11ea-8ef2-fd622f1a6d47.PNG)

create a model using CNN and compile the model

![](https://user-images.githubusercontent.com/60241219/88875932-c9b5b200-d1e7-11ea-9ade-5a6a2fd2cf1c.PNG)

![](https://user-images.githubusercontent.com/60241219/88875933-ca4e4880-d1e7-11ea-88d6-abafc3cdaf42.PNG)

Train the PCA transformed data using the model compiled and evaluate the model to get the loss and accuracy

![](https://user-images.githubusercontent.com/60241219/88875914-c4586780-d1e7-11ea-9749-98a9dbf45450.PNG)

Plot the loss and accuracy using Matplotlib

![](https://user-images.githubusercontent.com/60241219/88875922-c6bac180-d1e7-11ea-8245-032337defb14.PNG)

Save the model for further use and plot 8 reconstructed images that will be predicted

![](https://user-images.githubusercontent.com/60241219/88875923-c7535800-d1e7-11ea-8bfa-86222158c3c3.PNG)

Using the model predict labels from CNN for images above and plot the images

![](https://user-images.githubusercontent.com/60241219/88875926-c7ebee80-d1e7-11ea-88ff-cf03a504d003.PNG)

![](https://user-images.githubusercontent.com/60241219/88875928-c8848500-d1e7-11ea-8e94-1d14af5cb951.PNG)



