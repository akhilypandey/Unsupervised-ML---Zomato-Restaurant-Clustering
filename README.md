# Unsupervised-ML---Zomato-Restaurant-Clustering

## 📌 Project Overview

This project focuses on analyzing Zomato restaurant data using **Unsupervised Machine Learning techniques** to identify meaningful patterns and segment restaurants into distinct clusters.

By combining **structured data (cost, cuisines, ratings)** and **unstructured data (customer reviews)**, the project delivers deep insights into customer preferences and restaurant performance.

---

## 🎯 Business Objective

* Segment restaurants based on customer behavior and attributes
* Improve restaurant recommendations
* Identify high-performing and underperforming restaurants
* Help businesses optimize pricing and service strategies

---

## 📂 Dataset Description

The project uses two datasets:

1. **Restaurant Metadata**

   * Name
   * Cost
   * Cuisines
   * Category

2. **Customer Reviews**

   * Review Text
   * Rating
   * Reviewer Details

👉 Both datasets were merged to create a unified dataset for analysis.

---

## ⚙️ Tech Stack

* **Python**
* **Pandas, NumPy**
* **Matplotlib, Seaborn**
* **Scikit-learn**
* **NLTK (NLP Processing)**

---

## 🔍 Key Steps Performed

### 🧹 Data Preprocessing

* Handled missing values and duplicates
* Cleaned cost and rating columns
* Feature engineering (cost category, rating category)

### 🧠 NLP Processing

* Text cleaning (lowercase, punctuation removal)
* Stopword removal
* Lemmatization
* TF-IDF vectorization

### 📊 Exploratory Data Analysis

* 15+ visualizations using UBM approach
* Insights on pricing, ratings, cuisines, and reviews

### 🔬 Feature Engineering

* Combined numerical + textual features
* Applied scaling and PCA for dimensionality reduction

---

## 🤖 ML Models Used

### 1. KMeans Clustering

* Optimal clusters determined using Elbow Method
* Evaluated using Silhouette Score

### 2. Hierarchical Clustering

* Used dendrogram for cluster selection
* Compared cluster structures

### 3. DBSCAN

* Density-based clustering
* Identified noise/outliers

---

## 📈 Model Evaluation

* **Silhouette Score** used for evaluating clustering performance
* KMeans achieved the best cluster separation and interpretability

---

## 🏆 Final Model

✅ **KMeans Clustering** was selected as the final model due to:

* Better silhouette score
* Clear cluster separation
* Scalability for large datasets

---

## 📊 Key Insights

* Most restaurants fall in **mid-range pricing**
* High cost does not guarantee high ratings
* Certain cuisines dominate customer preferences
* Customer reviews provide strong sentiment signals

---

## 💡 Business Impact

* Helps Zomato improve recommendation systems
* Enables targeted marketing strategies
* Supports pricing optimization
* Enhances customer satisfaction

---

## 📦 Model Deployment

* Model saved using **joblib**
* Can be integrated into real-time recommendation systems

---

## 🔮 Future Scope

* Add sentiment analysis scoring
* Deploy as a web application
* Integrate real-time data
* Use advanced clustering (Gaussian Mixture Models)

---

## 🙋‍♂️ Author

**Akhil Pandey**
🔗 LinkedIn: [www.linkedin.com/in/akhil-pandey-a6883b240](http://www.linkedin.com/in/akhil-pandey-a6883b240)

---

## ⭐ If you found this project useful, give it a star!
