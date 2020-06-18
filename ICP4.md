**1. find the correlation between ‘survived’(target column) and ‘sex’ column for the Titanic use case in class.Do you think we should keep this feature?**

**code and output:**

![](https://user-images.githubusercontent.com/60241219/85079482-90236d00-b18c-11ea-8430-71a0cb77fb04.PNG)

In the above we have read the train and test data using pandas and combined both.

Took the 'sex','survived' columns grouped by sex and find the mean of survived after sorting them.

we then get the correlation values.

output shows correlation values of females  survived as 0.74(>0.5)

**2. Implement Naïve Bayes method using scikit-learn library.Use train_test_splitto create training and testing partEvaluate the model on testing partusing score and classification_report**

glass dataset is imported from local file system using a default function read_csv() in pandas.

Data is divided into Training data(80%) and testing data(20%) using train_test_split().

Classifier is created by using GaussianNB() and trained by feeding it with training data.

Predict the class label by using Features of testing data.

**code and output:**

![](https://user-images.githubusercontent.com/60241219/85079488-93b6f400-b18c-11ea-8de8-18f044c527f2.PNG)


**3. Implement linear SVM method using scikit-learn library.Use train_test_splitto create training and testing partEvaluate the model on testing part.using score and classification_report**

Data is divided into Training data(80%) and testing data(20%) using train_test_split().

Linear SVM Classifier is created by using SVC(kernel = 'linear').

Classifier is then trained by feeding it with training data.

Predict the class label by using Features of testing data.

**code and output:**

![](https://user-images.githubusercontent.com/60241219/85079491-96194e00-b18c-11ea-9b3a-17f4dcd34224.PNG)

This predicted value is then compared with known class label and evaluation parameters like accuracy, precision, recall are determined to calculate how the model works.

Linear SVM has the better accuracy with 0.48 than Naive bayes classifier(0.32).

Linear SVM works better for this dataset.

# References

https://stackabuse.com/implementing-svm-and-kernel-svm-with-pythons-scikit-learn/



