# Customer Segmentation for Insurance Retention Analysis

This project performs customer segmentation on vehicle insurance policy data using unsupervised machine learning techniques. The analysis identifies distinct customer segments based on behavioral patterns to support targeted retention strategies.

## Overview

The project applies multiple clustering algorithms to segment customers into groups with similar characteristics, enabling personalized marketing and retention efforts for an insurance company.

## Features

- **Data Preprocessing**: Cleaning, feature engineering, and encoding categorical variables
- **Dimensionality Reduction**: PCA for feature reduction while retaining 99% variance
- **Multiple Clustering Algorithms**:
  - K-Means Clustering
  - Agglomerative Hierarchical Clustering
  - Spectral Clustering
- **Cluster Evaluation**: Silhouette Score and Davies-Bouldin Index for quality assessment
- **Visualization**: Cluster analysis plots and performance metrics

## Dataset

The dataset `Vehicle_policies_2020.csv` contains vehicle insurance policy information including:
- Customer demographics (age, gender, area)
- Policy details (premium, effective date)
- Vehicle information (age, body type, value)
- Risk factors (credit score, traffic index)

## Algorithm Workflow

### 1. Data Loading and Exploration
- Load CSV data
- Handle missing values
- Feature engineering (age calculation from dates)

### 2. Data Preprocessing
- One-hot encoding for categorical variables (gender, area, vehicle body)
- Standardization of numerical features
- Sampling (35,000 records for performance)

### 3. Dimensionality Reduction
- PCA with 3 components (retaining 99% variance)
- Transform data to lower-dimensional space

### 4. Clustering Analysis
- **K-Means**: Elbow method for optimal k (2-5 clusters)
- **Agglomerative**: Hierarchical clustering with ward linkage
- **Spectral**: Graph-based clustering for non-convex clusters

### 5. Evaluation and Visualization
- Silhouette Score (higher is better, range -1 to 1)
- Davies-Bouldin Index (lower is better)
- Cluster distribution plots

## Requirements

- Python 3.7+
- pandas
- numpy
- scikit-learn
- matplotlib

## Installation

1. Install dependencies:
   ```bash
   pip install -r requirements.txt
   ```

## Usage

1. **Open the Jupyter Notebook**:
   ```bash
   jupyter notebook customer_segmentation.ipynb
   ```

2. **Run cells sequentially** to execute the complete analysis pipeline.

3. **Key Outputs**:
   - Cluster assignments for each customer
   - Evaluation metrics for each clustering method
   - Visualizations of cluster characteristics

## Results

- **Optimal Clusters**: 3 segments identified
- **Silhouette Score**: 0.96 (excellent clustering quality)
- **Davies-Bouldin Score**: 0.4 (good separation between clusters)
- **Business Insights**: Three distinct customer segments for targeted retention strategies

## Project Structure

```
Customer-Segmentation-Insurance-Retention-Analysis/
├── README.md                                    # Project documentation
├── requirements.txt                             # Python dependencies
├── customer_segmentation.ipynb                  # Main analysis notebook
├── Vehicle_policies_2020.csv                    # Dataset
└── Vehicle Insurance Customer Transaction.pdf   # Project report
```

## Clustering Algorithms Details

### K-Means Clustering
- Partitions data into k clusters
- Minimizes within-cluster sum of squares (WCSS)
- Elbow method used to determine optimal k

### Agglomerative Clustering
- Hierarchical clustering approach
- Builds clusters by merging similar data points
- Ward linkage minimizes variance increase

### Spectral Clustering
- Uses eigenvalues of similarity matrix
- Effective for non-convex cluster shapes
- Transforms data to spectral domain

## Evaluation Metrics

### Silhouette Score
- Measures how similar an object is to its own cluster vs other clusters
- Range: -1 (worst) to +1 (best)
- Higher scores indicate better clustering

### Davies-Bouldin Index
- Average similarity measure of each cluster with its most similar cluster
- Lower values indicate better clustering
- Considers both cluster separation and compactness

## Business Applications

- **Targeted Marketing**: Personalized campaigns for each segment
- **Retention Strategies**: Identify at-risk customers
- **Product Development**: Tailor insurance products to segment needs
- **Risk Assessment**: Segment-based premium adjustments

## Customization

- **Change Sample Size**: Modify `data.sample(35000)` for different dataset sizes
- **Adjust PCA Components**: Change `n_components` in PCA
- **Cluster Range**: Modify range in clustering loops
- **Add Features**: Include additional customer attributes for segmentation

## Troubleshooting

- **Memory Issues**: Reduce sample size or increase system RAM
- **Convergence Warnings**: Adjust clustering parameters or preprocessing
- **Plot Display**: Ensure matplotlib backend is configured for Jupyter

## Performance Notes

- Dataset sampling improves computational efficiency
- PCA reduces dimensionality while preserving variance
- Multiple algorithms provide comparative analysis
- Evaluation metrics guide algorithm selection
