# 👥 Customer Segmentation System

A Machine Learning project that groups customers into segments using K-Means Clustering based on customer demographics and purchasing behavior.

## 🚀 Features
- Customer Segmentation using K-Means
- Streamlit Web Application
- Real-time Segment Prediction
- PCA Visualization
- Elbow Method Analysis

## 📁 Dataset
Dataset: customer_segmentation.csv

### Features
- Age
- Income
- Total Spending
- Number of Web Purchases
- Number of Store Purchases
- Number of Web Visits per Month
- Recency

## 🤖 Model
- K-Means Clustering
- StandardScaler
- PCA

### Optimal Clusters
- K = 6

## 📊 Customer Segments
- Cluster 0: High Income Customers
- Cluster 1: Low Income Customers
- Cluster 2: Senior Customers
- Cluster 3: Frequent Visitors
- Cluster 4: Loyal Customers
- Cluster 5: Active Online Shoppers

## 📈 Visualizations
- Elbow Method
- PCA Cluster Plot
- Cluster Summary Analysis

## 💻 Streamlit App
Users can enter customer details and predict the customer segment instantly.

## ▶️ Run Project

pip install -r requirements.txt

streamlit run app.py

## 📦 Files
- app.py
- model.ipynb
- customer_segmentation.csv
- kmeans_model.pkl
- scaler.pkl

## 🛠️ Tech Stack
- Python
- Pandas
- NumPy
- Scikit-learn
- KMeans
- PCA
- Streamlit

## 👨‍💻 Author
Ram Vilas
