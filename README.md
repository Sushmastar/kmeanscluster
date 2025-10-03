# Mall Customer Segmentation using K-Means Clustering
This project applies the K-Means Clustering algorithm to group customers of a retail store based on their purchase history.  
Customer segmentation helps businesses understand their customers better and create targeted marketing strategies.
We are using the Mall Customer Dataset, which contains customer details such as:
- CustomerID – Unique ID for each customer
- Gender – Male/Female
- Age – Age of the customer
- Annual Income (k$) – Customer’s annual income in thousands
- Spending Score (1–100) – Score assigned by the mall based on customer spending patterns

Download Dataset: [Mall Customer Dataset](https://www.kaggle.com/datasets/shwetabh123/mall-customers)

# Technologies Used
- Python
- Pandas, NumPy (Data Handling)
- Matplotlib, Seaborn (Data Visualization)
- Scikit-learn (K-Means Clustering)
## Steps Involved
1. Import and explore the dataset
2. Data preprocessing and feature selection
3. Apply K-Means Clustering Algorithm
4. Use Elbow Method to find the optimal number of clusters
5. Visualize the customer segments

The customers are grouped into clusters based on Age, Annual Income, and Spending Score.  
This helps in identifying different customer segments such as:
- High Income, High Spending
- Low Income, High Spending
- Average Spenders
- Careful Spenders
- Target Customers

