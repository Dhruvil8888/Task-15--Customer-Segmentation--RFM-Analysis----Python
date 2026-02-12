Task 15: Customer Segmentation (RFM Analysis) — Python
📌 Project Overview

This project implements RFM (Recency, Frequency, Monetary) Analysis using Python to segment customers based on purchasing behavior.
RFM segmentation is widely used in marketing, CRM, and growth analytics to identify high-value customers and design targeted business strategies.

📂 Dataset

One of the following datasets was used:

Online Retail II (recommended)

E-Commerce Dataset

Customer Segmentation Dataset

The dataset contains transactional purchase records at the invoice level.

🛠 Tools & Technologies

Primary: Google Colab

Alternatives: Jupyter Notebook, Kaggle Notebook

Libraries:

pandas

numpy

matplotlib

📁 Repository Structure
Task_15_RFM_Analysis/
│
├── task15_rfm.ipynb
├── rfm_segments.csv
├── segment_actions.txt
└── README.md

🔹 1. Load & Clean Data
import pandas as pd
import numpy as np

df = pd.read_csv("online_retail.csv")

# Remove cancelled invoices and nulls
df = df[~df['InvoiceNo'].astype(str).str.startswith('C')]
df = df.dropna(subset=['CustomerID'])

🔹 2. Convert Date Column
df['InvoiceDate'] = pd.to_datetime(df['InvoiceDate'])

🔹 3. Compute RFM Metrics
snapshot_date = df['InvoiceDate'].max() + pd.Timedelta(days=1)

rfm = df.groupby('CustomerID').agg({
    'InvoiceDate': lambda x: (snapshot_date - x.max()).days,   # Recency
    'InvoiceNo': 'count',                                       # Frequency
    'TotalPrice': 'sum'                                         # Monetary
})

rfm.columns = ['Recency', 'Frequency', 'Monetary']
rfm.head()

🔹 4. Create RFM Score Buckets (Quantiles)
rfm['R_Score'] = pd.qcut(rfm['Recency'], 4, labels=[4,3,2,1])
rfm['F_Score'] = pd.qcut(rfm['Frequency'], 4, labels=[1,2,3,4])
rfm['M_Score'] = pd.qcut(rfm['Monetary'], 4, labels=[1,2,3,4])

rfm['RFM_Score'] = rfm['R_Score'].astype(str) + \
                   rfm['F_Score'].astype(str) + \
                   rfm['M_Score'].astype(str)

🔹 5. Assign Customer Segments
def segment_customers(row):
    if row['RFM_Score'] >= '444':
        return 'Champions'
    elif row['F_Score'] >= 3 and row['M_Score'] >= 3:
        return 'Loyal Customers'
    elif row['R_Score'] <= 2 and row['F_Score'] >= 3:
        return 'At Risk'
    elif row['R_Score'] == 1:
        return 'Lost'
    else:
        return 'Potential'

rfm['Segment'] = rfm.apply(segment_customers, axis=1)

🔹 6. Visualize Segment Distribution
import matplotlib.pyplot as plt

rfm['Segment'].value_counts().plot(kind='bar')
plt.title("Customer Segment Distribution")
plt.xlabel("Segment")
plt.ylabel("Number of Customers")
plt.show()

🔹 7. Export Segmentation Output
rfm.reset_index().to_csv("rfm_segments.csv", index=False)

📈 Business Actions per Segment (Example)

Champions

Exclusive offers and early access

Loyalty rewards programs

Personalized recommendations

Loyal Customers

Upsell and cross-sell campaigns

Referral incentives

Subscription programs

At Risk

Win-back discounts

Reminder and re-engagement emails

Personalized offers

(Detailed actions documented in segment_actions.txt)

📤 Deliverables

task15_rfm.ipynb – End-to-end RFM analysis notebook

rfm_segments.csv – Customer segmentation output

segment_actions.txt – Business strategies per segment

🎯 Final Outcome

The intern demonstrates the ability to:

Perform customer segmentation using RFM

Translate data into actionable business insights

Support marketing and retention strategies

Apply real-world analytics techniques in Python
