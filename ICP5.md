# 1.Delete all the outlierdata for the GarageArea field

* For this task you need to plot GaurageArea field and SalePrice in scatter plot, then check which numbers are anomalies.

First aquire the data and create environment

![](https://user-images.githubusercontent.com/60241219/85470172-45329c80-b574-11ea-8cf7-7557d0466e79.PNG)

Save the columns required which are GaurageArea field and SalePrice

![](https://user-images.githubusercontent.com/60241219/85470173-45cb3300-b574-11ea-8068-7fa424199072.PNG)

Plot the data with anomilies using scatter from matplotlib

Fliter the data based on the fields GaurageArea and SalePrice

![](https://user-images.githubusercontent.com/60241219/85470174-45cb3300-b574-11ea-9a66-e23b6f8d07ad.PNG)

Plot the data after filtering the anomilies

![](https://user-images.githubusercontent.com/60241219/85470175-45cb3300-b574-11ea-90e7-0673d89c6265.PNG)


# 2. Create Multiple Regression for the “wine quality” dataset. In this data set “quality” is the target label.

* You need to delete the null values in the data set

* You need to find the top 3 most correlated features to the target label(quality)

* Evaluate the model using RMSE and R2 score.

Import the data set

![](https://user-images.githubusercontent.com/60241219/85470187-4bc11400-b574-11ea-85dc-c83188ef2cc3.PNG)

* Save the numerical features of the data and pass it to the method called corr()

* filter and sort the output to print

* Using Dataframe in pandas find the null values, sum them and sort them.

* Give the column names to the new data.

* Fill the missing values with an average value.

![](https://user-images.githubusercontent.com/60241219/85470188-4bc11400-b574-11ea-9c09-371580fc4fb9.PNG)

* Build a linear model for the data.

* Use train_test_split() to split the data

* Create a classifier for the linear regression and fit the data into the classifier

* r-squared value is a measure of how close the data are to the fitted regression line using model.score() method 

* The RMSE measures the distance between our predicted values and actual values using model.mean_squared_error() method

![](https://user-images.githubusercontent.com/60241219/85470190-4bc11400-b574-11ea-800d-849ed1aeec1a.PNG)


 