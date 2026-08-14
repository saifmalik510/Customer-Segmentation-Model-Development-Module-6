# Customer-Segmentation-Model-Development-Module-6
## 📌 Project Overview

This project focuses on developing a **Customer Segmentation Model** using unsupervised machine learning techniques. The goal is to group customers into meaningful segments based on their purchasing behavior, demographics, campaign responses, and engagement with different purchasing channels.

The project uses **K-Means Clustering** to identify distinct customer groups and assigns meaningful business names to the resulting clusters.

---

## 🎯 Objectives

* Develop a reusable customer segmentation model.
* Select relevant customer features for clustering.
* Standardize numerical features before applying clustering.
* Determine customer groups using **K-Means Clustering**.
* Profile and interpret the identified customer segments.
* Assign meaningful business names to each segment.
* Save the trained model for future predictions.
* Generate a segmented customer dataset.

---

## 🛠️ Technologies Used

* **Python**
* **Pandas** – Data manipulation and analysis
* **NumPy** – Numerical operations
* **Scikit-learn** – StandardScaler and K-Means clustering
* **Joblib** – Model saving and loading
* **Jupyter Notebook** – Model development and experimentation
* **Matplotlib / Seaborn** – Data visualization

---

## 📊 Clustering Features

The following features were selected for customer segmentation:

| Feature                     | Description                                       |
| --------------------------- | ------------------------------------------------- |
| `Customer_Age`              | Age of the customer                               |
| `Income`                    | Customer income                                   |
| `Total_Spending`            | Total amount spent by the customer                |
| `Recency`                   | Number of days since the customer's last purchase |
| `Customer_Tenure`           | Length of customer relationship                   |
| `Family_Size`               | Size of the customer's family                     |
| `Total_Campaign_Acceptance` | Number of accepted marketing campaigns            |
| `NumWebPurchases`           | Purchases made through the website                |
| `NumStorePurchases`         | Purchases made in physical stores                 |
| `NumCatalogPurchases`       | Purchases made through catalogs                   |

Highly correlated/redundant features were excluded to improve the quality of clustering.

---

## 🤖 Machine Learning Approach

### 1. Feature Selection

Relevant customer features were selected based on their importance for understanding customer value and behavior.

### 2. Feature Scaling

Since the selected features have different ranges, **StandardScaler** was used to standardize them before clustering.

### 3. K-Means Clustering

The project uses **K-Means clustering with K = 4** to divide customers into four groups.

The model uses:

```python
KMeans(n_clusters=4, random_state=42, n_init=10)
```

### 4. Cluster Profiling

After clustering, each cluster is analyzed using average values of the selected features. Customer count and percentage of the total customer base are also calculated.

### 5. Business-Based Segment Naming

The clusters are converted into understandable business segments based on spending, income, and campaign-response behavior.

The possible segment names include:

* **High-Value Customers**
* **Premium & Campaign-Responsive Customers**
* **Emerging / Mid-Tier Customers**
* **Budget Shoppers**

> Cluster numbers can change when the model is retrained, so segment names are assigned based on the characteristics of each cluster rather than relying only on cluster numbers.

---

## 📁 Project Structure

```text
Customer-Segmentation-Model-Development/
│
├── Customer_Segmentation_Clustering_Model.ipynb
├── clustering_pipeline.py
├── clustering_model.joblib
├── customer_segments.csv
├── Customer_Segmentation_Presentation.pptx
├── Final_Project_Report.pdf
└── README.md
```

---

## 📄 File Descriptions

### `Customer_Segmentation_Clustering_Model.ipynb`

Jupyter Notebook containing the complete customer segmentation workflow, including model development, clustering, evaluation, visualization, and cluster interpretation.

### `clustering_pipeline.py`

A reusable Python pipeline containing the `CustomerSegmentationModel` class.

It provides functions for:

* Training the clustering model
* Predicting cluster assignments
* Predicting segment names
* Generating cluster profiles
* Saving the trained model
* Loading the trained model

### `clustering_model.joblib`

Saved trained clustering model that can be loaded and reused for future customer predictions.

### `customer_segments.csv`

Output dataset containing customer records along with their assigned cluster and business segment.

### `Customer_Segmentation_Presentation.pptx`

Presentation explaining the customer segmentation project, methodology, results, and business interpretation.

### `Final_Project_Report.pdf`

Detailed project report containing the analysis, methodology, findings, and conclusions.

---

## ▶️ How to Run the Project

### 1. Clone the Repository

```bash
git clone <your-github-repository-url>
cd Customer-Segmentation-Model-Development
```

### 2. Install Required Libraries

```bash
pip install pandas numpy scikit-learn joblib matplotlib seaborn jupyter
```

### 3. Run the Jupyter Notebook

```bash
jupyter notebook
```

Open:

```text
Customer_Segmentation_Clustering_Model.ipynb
```

and execute the cells sequentially.

---

## 🚀 Using the Clustering Pipeline

The trained model can also be used programmatically:

```python
from clustering_pipeline import CustomerSegmentationModel

model = CustomerSegmentationModel()

model.fit(engineered_df)

labels = model.predict(engineered_df)

segment_names = model.predict_segment_names(engineered_df)

profile = model.get_cluster_profile()
```

The trained model can be saved:

```python
model.save("clustering_model.joblib")
```

and loaded later:

```python
model = CustomerSegmentationModel.load("clustering_model.joblib")
```

---

## 📈 Output

The final output assigns every customer:

1. A **Cluster ID**
2. A **Business Segment Name**

Example:

| Customer   | Cluster | Segment                                 |
| ---------- | ------: | --------------------------------------- |
| Customer 1 |       0 | High-Value Customers                    |
| Customer 2 |       3 | Budget Shoppers                         |
| Customer 3 |       1 | Emerging / Mid-Tier Customers           |
| Customer 4 |       2 | Premium & Campaign-Responsive Customers |

*The exact cluster numbers and segment distribution depend on the trained model and dataset.*

---

## 💡 Business Applications

Customer segmentation can help businesses:

* Identify high-value customers.
* Create targeted marketing campaigns.
* Improve customer retention strategies.
* Personalize offers and promotions.
* Identify customers with low purchasing activity.
* Allocate marketing resources more effectively.
* Develop different strategies for different customer groups.

---

## 🔍 Key Learning Outcomes

Through this project, the following concepts were implemented:

* Unsupervised Machine Learning
* K-Means Clustering
* Feature Selection
* Feature Scaling
* Cluster Profiling
* Customer Segmentation
* Model Persistence
* Reusable ML Pipelines
* Business Interpretation of Machine Learning Results

---

## 👨‍💻 Project Module

**Module 6 – Customer Segmentation Model Development**

This project is part of a Machine Learning internship/project focused on applying machine learning techniques to real-world customer and marketing data.

---

## 📌 Conclusion

The project successfully develops a reusable **K-Means customer segmentation model** that groups customers according to their purchasing behavior, demographics, engagement, and marketing responses.

The resulting customer segments provide useful insights that can support **targeted marketing, customer relationship management, personalization, and business decision-making**.
