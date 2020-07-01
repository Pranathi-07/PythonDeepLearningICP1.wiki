# ICP7

__1. Change the classifier in the given code to__

__a.  SVMand see how accuracy changes__

* Importing the Libraries

* Preparing training & testing data using TFIDF transformation

* SVM Model training

* Predicting and calcluating Scores using SVM model

![](https://user-images.githubusercontent.com/60241219/86209673-b48e2a80-bb38-11ea-8e0f-d87dafd5b355.PNG)

__b. change the tfidfvectorizer to use bigram and see how the accuracy changes    TfidfVectorizer(ngram_range=(1,2))__

__c. Setargument stop_words='english'and see how accuracy changes__

* Changing the TFIDF to use Bigram and TFIDF with argument stop_words='english'

* Preparing testing and training data using Bigram TFIDF and with argument stop_words='english'

* Navie Bayes Model training on TFIDF transformation

* Predicting with TFIDF and getting score

* Navie Bayes Model training with Bigram TFIDF

* Predicting with Bigram TFIDF and getting score

* Navie Bayes Model training with TFIDF stopwords english

* Predicting with TFIDF stop words english and getting score

![](https://user-images.githubusercontent.com/60241219/86209675-b48e2a80-bb38-11ea-8a75-1e53753bb00b.PNG)

__2. Extract the following web URL text using BeautifulSoup https://en.wikipedia.org/wiki/Google__

__3. Save it in input.txt__

![](https://user-images.githubusercontent.com/60241219/86209676-b48e2a80-bb38-11ea-98ed-85e6b5983383.PNG)

__4. Apply the following on the “input.txt”and show output:__

_a. Tokenization_ : Applied word_tokenization and sentence_tokenization on the file.

![](https://user-images.githubusercontent.com/60241219/86209678-b526c100-bb38-11ea-95ff-3902f865b433.PNG)


![](https://user-images.githubusercontent.com/60241219/86209665-b35cfd80-bb38-11ea-9803-e0f6bb7f0eb9.PNG)

_b. POS_ : Applied POS using nltk.pos_tag() method after tokenization.

![](https://user-images.githubusercontent.com/60241219/86209663-b2c46700-bb38-11ea-9e85-71ddcdbd2302.PNG)

_c. Stemming_ : Applied PorterStemmer, LancastersStemmer and SnowballStemmer algorithms.

![](https://user-images.githubusercontent.com/60241219/86209668-b3f59400-bb38-11ea-9d24-737b88b785b6.PNG)

![](https://user-images.githubusercontent.com/60241219/86209669-b3f59400-bb38-11ea-8ef7-fb758dec65a4.PNG)

![](https://user-images.githubusercontent.com/60241219/86209671-b3f59400-bb38-11ea-99f8-a6e74c00585d.PNG)

_d. Lemmatization_ : Applied Lemmatization on the tokenized content.

![](https://user-images.githubusercontent.com/60241219/86209679-b5bf5780-bb38-11ea-9842-c489e6fa4774.PNG)

_e. Trigram_ : Applied ngrams with count 3 on the tokenized content.

_f. Named Entity Recognition_ : Applied Name Entity Recognization

![](https://user-images.githubusercontent.com/60241219/86209677-b48e2a80-bb38-11ea-8f97-cb1b0526be91.PNG) 