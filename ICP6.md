# 1.Apply K means clustering in this data set provided below:

* Remove any null values by the mean.

* Use the elbow method to find a good number of clusters with the KMeans algorithm

_In the below we fist import the data file_

![](https://user-images.githubusercontent.com/60241219/85806511-da6c9700-b714-11ea-80ed-74c9749578c9.PNG)

_we find the valuecounts for the TENURE column_

_Find all the null values sum them up for each column and print_

![](https://user-images.githubusercontent.com/60241219/85806504-d93b6a00-b714-11ea-8715-012c6bf8e710.PNG)

_find the mean of the the columns and assign them to the null values of that columns_

_Resize the data into data sets._

_implement the elbow method to know the number of clusters by setting range as 1 to 7_ 

_append the kmeans inertia to the array wcss and plot it as the y axis on the plot x axis being the number of clusters_

![](https://user-images.githubusercontent.com/60241219/85806507-d9d40080-b714-11ea-9f27-4b65b5ae9532.PNG)

# 2.Calculate the silhouette score for the above clustering

_from the graph we get the optimized clusters and apply that to the kmeans clusters value_

_Using kmeans classifier fit the data and get the predicted data_

_find the score using the method silhouette_score(x,y_cluster_kmeans) parameters being data and predicted data_

![](https://user-images.githubusercontent.com/60241219/85806508-d9d40080-b714-11ea-9cee-2e65896baef7.PNG)

# 3.Try feature scaling to see if it will improve the Silhouette score

# 4.Apply PCA on the same dataset.

_create an instance for the Standardscaler() method  later fit the data into the instance and transform the data using transform() method and save to a data variable for further use._

_use the kmeans classifier predict the cluster for each data point and predict the cluster for each data point_

_we get the score after scale data now we create a instance for PCA_

transform scaled data to PCA with transform() method.

![](https://user-images.githubusercontent.com/60241219/85806509-d9d40080-b714-11ea-9b8d-d1146cdac65e.PNG)


# Bonuspoints
**1.Apply kmeans algorithm on the PCA result and report your observation if the score improved or not?**

_use the kmeans classifier predict the cluster for each data point and predict the cluster for each data point for the PCA applied data_

_get the score after applying scaler, PCA and Kmeans_

![](https://user-images.githubusercontent.com/60241219/85806509-d9d40080-b714-11ea-9b8d-d1146cdac65e.PNG)

**2.Visualize the clustering of first bonus question**

_Use Scatter plot to visualize_

![](https://user-images.githubusercontent.com/60241219/85806510-d9d40080-b714-11ea-8fb6-43f38184b357.PNG)