#  Ship Engine Anomaly Detection  
**Detecting anomalous activity in marine engine sensor data**

## Project Overview
This project develops and evaluates an **anomaly detection system** for monitoring the operational health of a ship’s engine using real-world sensor data. The goal is to **identify abnormal engine behaviour early**, enabling predictive maintenance, reducing downtime, and preventing costly engine failures in the supply-chain and logistics industry.

The project was completed as part of the **Data Science with Machine Learning & AI Career Accelerator** at the **University of Cambridge**.

---

## Problem Statement
A shipping company requires a data-driven solution to:
- Monitor engine performance in real time
- Detect anomalous behaviour (expected at **~1–5% of observations**)
- Prevent mechanical failure, delivery delays, and safety risks

The task is to design, compare, and evaluate **statistical and machine-learning–based anomaly detection techniques** using multivariate engine sensor data.

---

## Dataset Description
The dataset consists of **19,535 observations** and **6 engine-related features**:

| Feature | Description |
|------|-----------|
| Engine RPM | Engine rotational speed |
| Lubrication Oil Pressure | Oil pressure level |
| Fuel Pressure | Fuel system pressure |
| Coolant Pressure | Cooling system pressure |
| Lubrication Oil Temperature | Oil operating temperature |
| Coolant Temperature | Engine coolant temperature |

The data shows **non-normal distributions**, skewness, and extreme values, making it suitable for anomaly detection rather than traditional regression or classification approaches.

---

## Methods Used

### 1 Interquartile Range (IQR) — Statistical
- Detects outliers independently per feature
- Simple and interpretable
- Limited scalability for high-dimensional data

**Key finding:**  
Most features fell within the expected 1–5% anomaly range, except **lubrication oil temperature**, which showed elevated anomalies (~13.4%), indicating potential operational risk.

---

### 2️ One-Class Support Vector Machine (Unsupervised ML)
- Learns the boundary of “normal” behaviour
- Considers **relationships between features**
- Sensitive to hyperparameters (`gamma`, `nu`)

**Tuning results:**
- Anomaly rates successfully adjusted to **~3%**
- PCA visualisation showed anomalies surrounding a dense core of normal observations

---

### 3️ Isolation Forest (Unsupervised ML)
- Efficient for large, high-dimensional datasets
- Identifies anomalies via recursive isolation
- Fewer hyperparameters (`contamination` only)

**Key strengths:**
- Fast execution
- Stable results
- Clear interpretability
- Consistent anomaly rates at **3–5%**

---

## Visual Analysis
- **Histograms & boxplots** reveal skewed distributions and extreme values
- **PCA projections** show anomalies dispersed around a dense normal cluster
- No evidence of systematic engine failure — anomalies are mostly **transient**

---

## Key Results
- All three methods successfully detected anomalies within expected bounds
- **Isolation Forest** proved most scalable and production-ready
- **One-Class SVM** captured feature interactions effectively but required careful tuning
- **IQR** provided fast insights but lacks multivariate context

---

## Conclusion
The analysis confirms that:
- Engine operation is **largely within normal parameters**
- Detected anomalies are likely caused by **usage patterns, load variation, or transient events**
- No indication of imminent engine failure

For real-world deployment:
- **Isolation Forest** is recommended for large-scale monitoring
- **One-Class SVM** is suitable for controlled environments with careful tuning
- **IQR** is useful for quick diagnostics and explainability

---

## Tools & Technologies
- Python  
- NumPy  
- Pandas  
- Scikit-learn  
- Matplotlib / Seaborn  
- PCA (Dimensionality Reduction)  

---

## Project Structure
```
├── Boruzs_Laszlo_CAM_C101_W5_Mini-project.ipynb
├── Boruzs_Laszlo_CAM_C101_W5_Mini-project.pdf
├── README.md
```

---

## Author
**Laszlo Boruzs**  
Data Science with Machine Learning & AI Career Accelerator  
University of Cambridge

---

## Academic Reference
CAM_DS_101 – Data Science with Machine Learning & AI Career Accelerator  
University of Cambridge (P4, 2025)
