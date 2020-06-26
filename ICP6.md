**# ICP6**

**Name : Sravani Garikapati**

**Class ID : 13**

**Video link : https://youtu.be/7fk0TuSVfXU**

**1.Apply K means clustering in this data set provided below:**

**https://umkc.box.com/s/a9lzu9qoqfkbhjwk5nz9m6dyybhl1wqy **

**• Remove any null values by the mean.**

**Source code:**

Reads the CSV file and checks whether dataset has null values or not. If yes, then replaces the nulls by mean.

![](https://github.com/garikapatisravani/PythonDeepLearning/blob/master/ICP6/screenshots/Q1_P1_Source.PNG)

**• Use the elbow method to find a good number of clusters with the KMeans algorithm**

**Source code:**

Elbow method is used to find the number of clusters

![](https://github.com/garikapatisravani/PythonDeepLearning/blob/master/ICP6/screenshots/Q1_P2_Source.PNG)

**Output:**

![](https://github.com/garikapatisravani/PythonDeepLearning/blob/master/ICP6/screenshots/Q1_P2_Output.PNG)

From the above plot we get K as 3.

**2.Calculate the silhouette score for the above clustering**

**Source code:**

Builds the model and calculates the silhouette score

![](https://github.com/garikapatisravani/PythonDeepLearning/blob/master/ICP6/screenshots/Question2_Source.PNG)

**Output:**

![](https://github.com/garikapatisravani/PythonDeepLearning/blob/master/ICP6/screenshots/Question2_Output.PNG)


**3.Try feature scaling to see if it will improve the Silhouette score**

**Source code:**

Scaling the data and then applying KMeans

![](https://github.com/garikapatisravani/PythonDeepLearning/blob/master/ICP6/screenshots/Question3_Source.PNG)

**Output:**

![](https://github.com/garikapatisravani/PythonDeepLearning/blob/master/ICP6/screenshots/Question3_Output.PNG)

**4.Apply PCA on the same dataset.**

**Source code:**

![](https://github.com/garikapatisravani/PythonDeepLearning/blob/master/ICP6/screenshots/PCA_Source.PNG)

***** Bonus points**

**1.Apply kmeans algorithm on the PCA result and report your observation if the score improved or not?**

**a.You can try different variation like PCA+KMEANS , SCALING+PCA+KMEANS. **

**Source code:**

![](https://github.com/garikapatisravani/PythonDeepLearning/blob/master/ICP6/screenshots/Bonus_Question1_Source.PNG)

**Output:**

![](https://github.com/garikapatisravani/PythonDeepLearning/blob/master/ICP6/screenshots/Bonus_Question1_Output.PNG)

**2.Visualize the clustering of first bonus question**

**Source code:**

![](https://github.com/garikapatisravani/PythonDeepLearning/blob/master/ICP6/screenshots/Bonus_Question2_Source.PNG)

**Output:**

![](https://github.com/garikapatisravani/PythonDeepLearning/blob/master/ICP6/screenshots/Bonus_Question2_Output.PNG)
