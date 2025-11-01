#  KMeans-SVM Intrusion Detection System

##  Overview
This project implements an efficient **Intrusion Detection System (IDS)** using a hybrid machine learning approach that combines **K-Means clustering** with **Support Vector Machine (SVM)** classification.  
The system analyzes network connection data to detect and classify potential security threats in real time.

---

##  Features
- **Hybrid Machine Learning Approach:** Combines unsupervised K-Means clustering with supervised SVM classification  
- **Automatic Cluster Detection:** Uses the Elbow Method to determine the optimal number of clusters  
- **High Accuracy:** Achieves >99% accuracy in detecting network intrusions  
- **Multi-class Classification:** Capable of identifying different types of network attacks  
- **Comprehensive Evaluation:** Provides detailed performance metrics and visualizations  
- **Model Persistence:** Saves trained models for future use without retraining  

---

##  Model Performance

| Metric | Score |
|--------|--------|
| **Test Accuracy** | 99.01% |
| **Precision** | 0.99 |
| **Recall** | 0.99 |
| **F1-Score** | 0.99 |

These metrics were obtained after training the hybrid **K-Means + SVM** model on the **KDD99 dataset**.  
The system demonstrates excellent performance in distinguishing between normal network traffic and various types of intrusions.

---

##  How It Works
1. **Data Preprocessing:** Network connection data is encoded, normalized, and prepared for analysis  
2. **Cluster Analysis:** K-Means clustering groups similar data points to reduce complexity  
3. **Optimal Cluster Selection:** Elbow Method automatically determines the best number of clusters  
4. **Classification:** SVM model trained on clustered data for intrusion detection  
5. **Prediction:** New network connections are classified as normal or anomalous  

---

##  Dataset Setup

>  **Important:** Dataset preparation is required before running the notebook.

1. ###  Download the Dataset
- Download the **KDD99 dataset**   
- You can find it here:  
  👉 [KDD-99 Dataset](https://www.kaggle.com/datasets/hassan06/nslkdd)

2. ###  Google Drive Setup (for Google Colab)
```python
# The notebook includes this step:
from google.colab import drive
drive.mount('/content/drive')

# Create the required directory structure in your Google Drive
path = "/content/drive/My Drive/kmeans_svm_results"
```

3. ###  File Placement
- Place your dataset file (e.g., **train.csv**) in the `kmeans_svm_results` folder.  
- Ensure the file is named **train.csv** or update the file path in the notebook accordingly.

---

##  Dataset Information
The **KDD99 dataset** contains:
- **41 features** per network connection  
- **5 main categories:** Normal, DOS, R2L, U2R, and Probe attacks  
- **Binary classification:** Normal (0) vs Anomaly (1)

---

##  Technologies Used
-  **Scikit-learn** – For machine learning algorithms (K-Means, SVM)  
-  **Pandas & NumPy** – For data manipulation and numerical computations  
-  **Matplotlib & Seaborn** – For data visualization and results plotting  
-  **Kneed** – For automatic elbow detection in cluster analysis  
-  **Joblib** – For model serialization and persistence

---

##  Setup and Usage

1. ###  Clone the Repository
```bash
git clone https://github.com/Harshithr2005/KMeans-SVM-Intrusion-Detection.git
cd KMeans-SVM-Intrusion-Detection
```
2. ### Install dependencies:
```bash
pip install -r requirements.txt
```
3. ### Dataset Setup (Required)

- **Download** the KDD99 dataset and place it in your **Google Drive**.  
- Ensure the file is accessible at the path specified in the notebook.  


4. ### Run the Analysis

- Open `Notebook/main.ipynb` in **Google Colab**.  
- **Important:** Update the file path if your dataset is located elsewhere.  
- Execute **all cells sequentially**.

   The notebook will:
    -  Mount Google Drive and load the dataset  
    -  Preprocess the data (encoding, normalization)  
    -  Determine optimal clusters using the elbow method  
    -  Train **K-Means** and **SVM** models  
    -  Evaluate performance and generate visualizations  
    -  Save trained models and results  


5. ### View Results

- **Accuracy metrics** and **classification report**  
- **Elbow method graph** for cluster selection  
- **Confusion matrix** visualization  
- **Cross-validation** results  
- All results are saved to your Google Drive.

---

##  Project Structure

```text
KMeans-SVM-Intrusion-Detection/
│
├── data/
│   └── sample_train.csv           # Sample training data structure
│
├── models/
│   ├── svm_model.pkl              # Trained SVM classifier
│   ├── kmeans_model.pkl           # Trained K-means model
│   └── scaler.pkl                 # Feature normalization scaler
│
├── Notebook/
│   └── main.ipynb                 # Complete implementation notebook
│
├── results/
│   ├── elbow_method_graph.png     # Optimal cluster visualization
│   ├── classification_report.txt  # Detailed performance metrics
│   └── confusion_matrix_temp.png  # Confusion matrix
│
├── requirements.txt
└── README.md
```

---

##  Key Results

- **Optimal Clusters:** 3 (automatically determined by the elbow method)  
- **Training Time:** Significantly reduced through clustering  
- **False Positive Rate:** Minimal false alarms  
- **Cross-validation Accuracy:** Consistent performance across different data splits  

---

##  Notes

-  **Dataset Requirement:** You must download and place the **KDD99 dataset** in the specified location before running the notebook.  
-  The implementation follows the methodology from the research paper  
  *"A SVM and K-means Clustering based Fast and Efficient Intrusion Detection System"*.  
-  Works efficiently on **CPU** — no GPU required.  
-  Models are saved for **deployment without retraining**.  
-  Comprehensive visualizations help in understanding the clustering and classification process.  

---

##  Troubleshooting

-  If you get **file not found** errors, verify the dataset path in the notebook.  
-  Ensure **Google Drive is properly mounted** in Colab.  
-  Check that the dataset file has the **correct name and format**.  

---

##  License

This project is licensed under the **MIT License**.

