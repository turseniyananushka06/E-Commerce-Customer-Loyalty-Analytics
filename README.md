# E-Commerce Customer Loyalty Analytics

Final Year Internship Project:

**E-Commerce Customer Loyalty Analytics: Segmenting Shoppers by Lifetime Value and Purchase Behaviour Using Hierarchical Clustering Refined by K-Means**

## Objective

This project analyzes customer loyalty and purchasing behavior using:

- Customer Lifetime Value
- Total Spending
- Purchase Frequency
- Average Order Value
- Loyalty Points
- Satisfaction Score
- Additional behavior fields such as website visits, return rate, age, gender, and membership years

The modeling workflow first applies hierarchical clustering to estimate the best number of clusters, then trains a K-Means model using that selected K. The app profiles each customer segment and provides business recommendations.

## Project Structure

```text
project/
|-- data/
|   `-- Ecommerce_Customer_Loyalty_Data.csv
|-- notebooks/
|   `-- EDA.ipynb
|-- models/
|   |-- scaler.pkl
|   |-- kmeans_model.pkl
|   `-- label_encoder.pkl
|-- outputs/
|   |-- dendrogram.png
|   |-- elbow_curve.png
|   |-- cluster_distribution.png
|   `-- correlation_heatmap.png
|-- app.py
|-- train_model.py
|-- requirements.txt
|-- README.md
`-- utils.py
```

## Setup

Place the dataset here:

```text
project/data/Ecommerce_Customer_Loyalty_Data.csv
```

Install dependencies:

```bash
pip install -r requirements.txt
```

Train the clustering pipeline:

```bash
python train_model.py
```

Launch the Streamlit application:

```bash
streamlit run app.py
```

## Dataset Columns

The pipeline expects these columns. Spaces in CSV headers are automatically normalized to underscores.

```text
Age
Gender
Membership_Years
Total_Orders
Avg_Order_Value
Total_Spending
Purchase_Frequency
Website_Visits
Return_Rate
Satisfaction_Score
Loyalty_Points
Customer_Lifetime_Value
```

`Customer_ID` is optional and is removed from model training when present.

## Generated Outputs

Running `python train_model.py` creates:

- `outputs/correlation_heatmap.png`
- `outputs/distribution_plots.png`
- `outputs/boxplots.png`
- `outputs/pairplot.png`
- `outputs/customer_lifetime_value_analysis.png`
- `outputs/spending_analysis.png`
- `outputs/feature_importance.png`
- `outputs/dendrogram.png`
- `outputs/elbow_curve.png`
- `outputs/silhouette_scores.png`
- `outputs/cluster_distribution.png`
- `outputs/pca_clusters.png`
- `outputs/clustering_evaluation.csv`
- `outputs/cluster_profiles.csv`
- `outputs/customer_segments.csv`

The saved model artifacts are:

- `models/scaler.pkl`
- `models/kmeans_model.pkl`
- `models/label_encoder.pkl`
- `models/model_metadata.json`

## Streamlit App Features

- Dashboard with dataset overview, KPI cards, and cluster distribution
- EDA section with interactive charts and generated plot previews
- Customer segmentation form with model-based prediction
- Batch prediction for uploaded customer CSV files
- PCA 2D cluster visualization
- Interactive Plotly segment explorer
- Downloadable customer segmentation report

## Evaluation Metrics

The training script calculates:

- Silhouette Score
- Davies-Bouldin Index
- Calinski-Harabasz Score

These are saved in `outputs/clustering_evaluation.csv` and displayed in the generated report.
