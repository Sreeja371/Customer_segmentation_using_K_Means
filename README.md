# 🧠 Customer Segmentation using K-Means

This project applies **unsupervised machine learning (K-Means clustering)** to group mall customers based on their **Annual Income** and **Spending Score**.  
The goal is to help businesses understand customer behavior, identify target segments, and enable **data-driven marketing strategies**.

---

## 📊 Problem Statement

Retailers often struggle to target the right audience effectively.  
This project solves that by clustering customers into distinct groups, helping the business:

- Identify **premium and budget** customers  
- **Personalize marketing** campaigns  
- **Optimize resource allocation**  

---

## 🧰 Tools and Libraries

- **Language:** Python  
- **Libraries:** NumPy, Pandas, Matplotlib, Seaborn, Scikit-learn  
- **Environment:** Jupyter Notebook / VS Code  

---

## 📂 Dataset

**Dataset Name:** Mall Customers Dataset  
**Source:** [Kaggle – Customer Segmentation Tutorial in Python](https://www.kaggle.com/datasets/vjchoudhary7/customer-segmentation-tutorial-in-python)

**Attributes:**
- CustomerID  
- Gender  
- Age  
- Annual Income (k$)  
- Spending Score (1–100)  

---

## 🧩 Methodology

1. **Data Preprocessing**
   - Load and inspect dataset  
   - Handle missing values  
   - Select features: *Annual Income* and *Spending Score*  

2. **Finding Optimal Clusters**
   - Use **Elbow Method** to determine the best number of clusters (`k = 5`)

3. **Model Building**
   - Apply **K-Means Clustering** to group customers

4. **Visualization**
   - Plot **customer clusters** and **centroids** using Matplotlib & Seaborn  

---

## 📈 Results and Insights

| Cluster | Avg Income | Avg Spending Score | Description |
|----------|-------------|--------------------|--------------|
| 1 | 55.3 | 49.5 | Mid-income, moderate spenders |
| 2 | 86.5 | 82.1 | High-income, high spenders |
| 3 | 88.2 | 17.1 | High-income, low spenders |
| 4 | 26.3 | 20.9 | Low-income, low spenders |
| 5 | 25.7 | 79.3 | Low-income, impulsive buyers |

### 🟢 Business Insight
These clusters can help marketing teams tailor campaigns — e.g.:
- Offer **loyalty rewards** to Cluster 2  
- Provide **budget deals** to Cluster 4  
- Retain Cluster 5 with **exclusive discounts**  

---

## 📷 Visualizations

**Elbow Method:**

![Elbow Method](images/elbow_method.png)

**Customer Clusters:**

![Customer Clusters](images/clusters.png)

---

## 🚀 How to Run

```bash
# Clone this repository
git clone https://github.com/your-username/Customer-Segmentation-using-KMeans.git

# Navigate to the folder
cd Customer-Segmentation-using-KMeans

# Install dependencies
pip install -r requirements.txt

# Run the Jupyter Notebook
jupyter notebook
