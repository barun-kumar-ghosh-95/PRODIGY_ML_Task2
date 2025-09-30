# PRODIGY_ML_Task2

# Customer Segmentation using K-Means Clustering

## Project Overview
This project uses K-Means clustering to segment customers based on their annual income and spending score. 
The goal is to identify distinct customer groups to help businesses with targeted marketing and personalized offers.

## Dataset
- Dataset: `Mall_Customers(1).csv`
- Features used for clustering:
  - Annual Income (k$)
  - Spending Score (1-100)

## Methodology
1. Load and inspect the dataset using pandas.
2. Select relevant features for clustering (Annual Income and Spending Score).
3. Use the Elbow Method to determine the optimal number of clusters.
4. Train the K-Means model with the optimal number of clusters.
5. Visualize the clusters and centroids for analysis.

## Results / Insights
- Customers are segmented into 5 groups:
  - Careful
  - Standard
  - Target
  - Careless
  - Sensible
- Scatter plot shows clusters with centroids.
- Insights can help design targeted marketing strategies.

## How to Run
1. Clone the repository:
   ```bash
   git clone https://github.com/barun-kumar-ghosh-95/PRODIGY_ML_Task2.git

   Install dependencies:

#2.Install Dependencies
pip install pandas matplotlib scikit-learn


Run the Python script or Jupyter Notebook to see clustering results.

#3.Requirements

Python 3.x

pandas

matplotlib

scikit-learn

   
