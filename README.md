K-Means Clustering with Five Optimizers

Project Overview

This project applies K-Means Clustering to the Iris Dataset using five optimization algorithms to select the optimal number of clusters. The Silhouette Score is used to evaluate clustering performance.

Dataset

* Dataset: Iris Dataset
* Number of samples: 150
* Number of features: 4
* Learning type: Unsupervised Learning
* Target labels are excluded from the clustering process.

Clustering Algorithm

K-Means Clustering

K-Means groups similar data points into clusters by minimizing the distance between data points and their assigned cluster centroids.

Five Optimization Algorithms

1. Gradient Descent (GD)
2. Stochastic Gradient Descent (SGD)
3. Mini-Batch Gradient Descent
4. RMSprop
5. Adam

The optimizers are used to search for the best number of clusters (K), ranging from 2 to 10. Finite-difference estimates are used because the number of clusters is discrete.

Evaluation Metric

Silhouette Score

The Silhouette Score ranges from -1 to 1. Higher values generally indicate better cluster separation and cohesion.

Project Steps

* Import libraries and load the dataset.
* Perform exploratory data analysis.
* Split and standardize the data.
* Apply K-Means clustering.
* Optimize the number of clusters using five optimizers.
* Calculate and compare Silhouette Scores.
* Evaluate the selected clustering on unseen data.
* Visualize clusters using PCA.
* Compare optimizer results with a Grid Search reference.
* Export the results to a CSV file.

Technologies Used

* Python
* NumPy
* Pandas
* Matplotlib
* Scikit-learn
* Jupyter Notebook
* Kaggle

Kaggle Notebook

View the Complete Project on Kaggle

Project Files

* KMeans_Five_Optimizers_Silhouette.ipynb
* README.md

Conclusion

This project investigates how different optimization algorithms can be used to select the number of clusters in K-Means and compares their performance using the Silhouette Score.

Author

Hussein Zaid Al-Otoum
