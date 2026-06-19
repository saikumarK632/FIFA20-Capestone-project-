⚽ FIFA 20 Player Analysis & Clustering Using Machine Learning


📌 Project Overview

This project focuses on analyzing and discovering hidden patterns in the FIFA 20 player dataset using Machine Learning and Data Science techniques. The main objective is to group football players based on their playing attributes, skills, and performance characteristics to identify similar player profiles.

The project includes complete data preprocessing, exploratory data analysis, feature engineering, dimensionality reduction, and unsupervised learning approaches to build meaningful player clusters.

🎯 Objectives

Analyze FIFA 20 player attributes and performance metrics
Clean and preprocess real-world football data
Handle missing values and data inconsistencies
Engineer meaningful features for clustering
Reduce high-dimensional data using PCA
Identify similar player groups using clustering algorithms
Evaluate and compare different clustering techniques


🛠️ Data Preprocessing & Feature Engineering

The dataset was prepared by applying several preprocessing techniques:

Handled missing values in financial attributes such as:
Wage
Value
Release Clause
Removed goalkeeper-specific attributes to avoid distortion in outfield player clustering
Separated goalkeeper and outfield players using position-based filtering
Converted categorical features into numerical format:
Preferred Foot Encoding
Work Rate Encoding
Extracted and grouped player positions from raw position strings
Applied feature scaling using StandardScaler to normalize numerical attributes
📊 Dimensionality Reduction

Due to the high number of player skill attributes, Principal Component Analysis (PCA) was applied.

Benefits:

Reduced feature complexity
Improved clustering performance
Removed redundant information
Enabled 2D visualization of player groups

The first few principal components retained the majority of the important information from the original features.

🤖 Machine Learning Algorithms Used

1. K-Means Clustering
Groups players into predefined clusters
Optimal number of clusters selected using:
Elbow Method
Silhouette Score
2. Agglomerative Hierarchical Clustering
Builds clusters using hierarchical relationships
Uses Ward linkage for better separation
3. Gaussian Mixture Model (GMM)
Probability-based clustering approach
Assigns players based on cluster probability distribution
4. DBSCAN
Density-based clustering algorithm
Detects:
Natural clusters
Outliers/noise players
📈 Model Evaluation

Clustering performance was evaluated using:

Silhouette Score
Measures cluster separation quality
Davies-Bouldin Index
Evaluates similarity between clusters
Calinski-Harabasz Score
Measures cluster compactness and separation

📊 Visualization

Created visual insights using:

PCA 2D scatter plots
Cluster distribution plots
Feature analysis charts

These visualizations help understand player similarities and differences across clusters.

💻 Technologies Used
Python
Pandas
NumPy
Scikit-learn
Matplotlib
Seaborn
PCA
K-Means
Agglomerative Clustering
Gaussian Mixture Model
DBSCAN
🚀 Key Outcomes
Successfully processed FIFA 20 player data
Identified groups of similar players based on attributes
Compared multiple clustering algorithms
Generated meaningful player segmentation insights
Built an end-to-end unsupervised machine learning pipeline

This project demonstrates practical skills in Data Cleaning, Feature Engineering, Dimensionality Reduction, Unsupervised Learning, and Machine Learning Model Evaluation.
