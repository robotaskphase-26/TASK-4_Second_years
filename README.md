# Task 5: Unsupervised Learning


<p align="center">
  <img src="https://miro.medium.com/v2/resize:fit:1100/format:webp/1*J82NuhOBp0yCOkU3J5Q_Jw.png" alt="Machine Learning Logo" width="500"/>
</p>

---

# 📄 Task Description  

1. Using the **Dry Beans** dataset (`Dry_Beans_Dataset.csv`), write a **Python program** to implement the **K-Means clustering algorithm entirely from scratch** without using any library functions such as `sklearn.cluster.KMeans`.

   The clustering must be performed using the full set of geometric and shape-related variables (excluding the `Class` label column during training so that clustering remains strictly unsupervised), including:

   - Area  
   - Perimeter  
   - MajorAxisLength  
   - MinorAxisLength  
   - AspectRation  
   - Eccentricity  
   - ConvexArea  
   - EquivDiameter  
   - Extent  
   - Solidity  
   - roundness  
   - Compactness  
   - ShapeFactor1  
   - ShapeFactor2  
   - ShapeFactor3  
   - ShapeFactor4  

   *(Note: You may optionally use the `Class` column afterward to evaluate and compare how well your K-Means clusters align with the actual bean varieties.)*

2. Before applying K-Means, perform **feature scaling** and **PCA (Principal Component Analysis)** for **dimensionality reduction and preprocessing**.  
   - Explain the **variance retained** and justify your choice of the number of principal components.

3. Write a **brief report on Support Vector Machines (SVM)**.

---

---

## 📋 Deliverables  

1. Python code implementing:  
   - K-Means clustering (from scratch)  
   - PCA preprocessing  
   - Cluster visualization and interpretation   

2. Report/documentation covering:  
   - SVM explanation

---

## Dataset

- [Dry_Beans_Dataset](datasets/Dry_Beans_Dataset.csv) → dataset for K-Means and PCA

---

## 📚 References  

- [Machine Learning Playlist](https://www.youtube.com/watch?v=vStJoetOxJg&list=PLkDaE6sCZn6FNC6YRfRQc_FbeQrF8BwGI) 
- [Logistic Regression](https://www.youtube.com/watch?v=S6iuhdYsGC8&t)
- [K-Means Clustering implementation](https://www.youtube.com/watch?v=5w5iUbTlpMQ&)
- [PCA implementation](https://www.youtube.com/watch?v=Rjr62b_h7S4)
- [NumPy Documentation](https://numpy.org/doc/)  
- [Matplotlib Documentation](https://matplotlib.org/stable/users/index.html)
- [Pandas Documentation](https://pandas.pydata.org/docs/)

---

📌 **Deadline:** **[12th December]**