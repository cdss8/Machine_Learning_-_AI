## AI-ML

### 1 Analysis and visualization

Python program that loads a dataset, performs exploratory data analysis on this data, and visualizes a set of dependencies between attributes in the options listed below using the matplotlib and sns libraries. The program:

1. Obtains a description of the dataset and a list of attributes, and obtains the number of missing values for each attribute.
2. Handles missing values (deleting rows/deleting attributes/changing values)
3. Creates a pairplot for five features from the dataset.
4. Selects at least two attributes with a specific value distribution and displays this distribution using histograms and kdeplot, jointplot.
5. Selects some of the attributes and view the correlation between them in the form of a heatmap. Then creates a heatmap showing only high values of direct and inverse correlation.
6. Selects three attributes (with a specific value distribution), a target variable (categorical), and displays area charts (box plot) for them.
7. Visualizes some statistics for various attributes using the following tools: Violinplot, Countplot, FacetGrid, Stripplot, Swarmplot, Catplot, Pie.d in the data.

Datasets:

1. https://archive.ics.uci.edu/ml/datasets/Forest+Fires;
2. https://archive.ics.uci.edu/ml/datasets/Wine+Quality, winequality-red.csv;
3. https://archive.ics.uci.edu/ml/datasets/Bike+Sharing+Dataset, day.csv;

### 2 Classifiers

Python program that loads a dataset and performs the tasks of building binary classifiers, selecting model hyperparameters, and analyzing the performance of classification models.

1. Performs preprocessing of the dataset.
2. Builds classification models using the RandomForest, DecisionTree, and LogisticRegression algorithms.
3. Visualizes the importance values of the features for the models.
4. Writes a short conclusion about the most interesting dependencies you discovered as a result of completing the work.

Datasets:

1. https://archive.ics.uci.edu/ml/datasets/Covertype

### 3 Regression

Python program that trains four regression models built on a dataset using four algorithms:

1. Linear regression
2. Polynomial regression
3. Regressor based on a random forest, and one of the following tools:
   1. Gaussian Process Regression
   2. Support Vector Regression
   3. Gradient Boosting Regressor
4. AdaBoost Regressor.
   The goal is to investigate the performance of algorithms with different hyperparameter values.

Samples:

1. Forest fires (https://archive.ics.uci.edu/ml/datasets/Forest+Fires);
2. Wine quality (https://archive.ics.uci.edu/ml/datasets/Wine+Quality), file winequality-red.csv;
3. Wine quality (https://archive.ics.uci.edu/ml/datasets/Wine+Quality), file winequality-white.csv;
4. Bike sharing (https://archive.ics.uci.edu/ml/datasets/Bike+Sharing+Dataset), file day.csv;
5. Bicycle rental (https://archive.ics.uci.edu/ml/datasets/Bike+Sharing+Dataset), file hour.csv;

### 4 Data clustering

Python program that performs a clustering algorithm. As a data set, selects one of REGRESSION datasets.
For clustering, the program selects two arbitrary numerical features, adjusting the signs to a standard scale, if necessary.

Uses the following clustering algorithms:

1. K-means
2. Agglomerative clustering
3. DBScan.

The program also conducts an experiment to identify the optimal number of clusters; for each result. Also derivates some quality metric (for example, silhouette coefficient or others). Also plots the clusters and centroids (K-means) for each solution and their hyperparameters. And the end, selects the best combination of algorithm and hyperparameters

### 5 Data clustering

Python program that trains a Neural Network classifier and regressor using the Keras library. The program uses the datasets we investigated in 2 and 3, CLASSIFIERS AND REGRESSION respectively, as the training sets. Also it selects the features used in training and, if necessary, perform their preprocessing. The program splits the dataset into training and test sets. The goal is to investigate the performance of the training algorithms with different values of the network structure and training parameters (hyperparameters) and select the best values for the latter.
