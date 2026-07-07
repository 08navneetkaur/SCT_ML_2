# SCT_ML_02 - Customer Segmentation using K-Means Clustering

## 📌 Task Objective

Develop a K-Means Clustering model to group customers of a retail store based on their purchase behavior using the Mall Customers dataset.

This project demonstrates the application of an unsupervised machine learning algorithm for customer segmentation.

---

## 📂 Dataset

**Dataset:** Mall Customers Dataset

The dataset contains the following features:

- CustomerID
- Gender
- Age
- Annual Income (k$)
- Spending Score (1-100)

For clustering, the following features were selected:

- Annual Income (k$)
- Spending Score (1-100)

---

## 🛠️ Technologies Used

- Python
- Pandas
- Matplotlib
- Scikit-learn
- Jupyter Notebook

---

## 🚀 Project Workflow

1. Import required libraries
2. Load the dataset
3. Explore the dataset
4. Check for missing values
5. Select relevant features
6. Use the Elbow Method to determine the optimal number of clusters
7. Train the K-Means clustering model
8. Assign cluster labels to each customer
9. Visualize customer segments and cluster centroids

---

## 📊 Model Used

**Algorithm:** K-Means Clustering

K-Means is an unsupervised machine learning algorithm that groups similar data points into clusters based on feature similarity.

---

## 📈 Visualization

The project includes:

- Elbow Method graph for selecting the optimal number of clusters
- Customer Segmentation Scatter Plot
- Cluster Centroids

---

## 📁 Project Structure

```
SCT_ML_02/
│
├── Mall_Customers.csv
├── main.ipynb
├── requirements.txt
├── README.md
└── .gitignore
```

---

## ▶️ How to Run

1. Clone this repository

```bash
git clone https://github.com/08navneetkaur/SCT_ML_2.git
```

2. Install the required libraries

```bash
pip install -r requirements.txt
```

3. Open the notebook

```bash
jupyter notebook
```

4. Run all cells.

---

## 📌 Results

- Successfully identified customer segments using K-Means Clustering.
- Used the Elbow Method to determine the optimal number of clusters.
- Visualized different customer groups and their centroids.

---

## 👩‍💻 Author

**Navneet Kaur**

GitHub: https://github.com/08navneetkaur

LinkedIn: https://www.linkedin.com/in/navneet-kaur-936bb430a