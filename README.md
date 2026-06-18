# 📊 Donor Segmentation & Behavioral Profiling Using Data Mining

## 📌 Project Overview

This project was developed for a charity organization with the goal of identifying high-value benefactors and supporting data-driven fundraising and marketing strategies.

The analysis combines donor demographic information with donation transaction records to uncover behavioral patterns, segment benefactors into meaningful groups, and profile the characteristics of highly engaged donors.

---

## 🎯 Project Objectives

* Segment benefactors based on donation behavior.
* Identify high-value donor groups for targeted campaigns.
* Profile donor characteristics using demographic and behavioral variables.
* Generate actionable insights to improve fundraising effectiveness and donor engagement.

---

## 📂 Dataset

The project uses two datasets:

### Benefactors Data

Contains:

* User ID
* Gender
* State
* Birth Date
* Referral Source

### Transactional Data

Contains:

* Transaction ID
* Payment Date
* Payment Amount
* Donation Type

---

## 🛠 Data Preparation

The following preprocessing steps were performed:

* Data cleaning and quality assessment
* Missing value treatment
* Transaction filtering
* Aggregation of donation records
* Age calculation and categorization
* State categorization (Tehran, Alborz, Other)
* Feature engineering

---

## 📈 RFM-D Analysis

Behavioral indicators were constructed for each benefactor:

* **Recency (R):** Days since last donation
* **Frequency (F):** Number of donations
* **Monetary (M):** Total donation amount
* **Duration (D):** Time between first and last donation

These metrics were categorized and scored to build donor behavioral profiles.

---

## 🤖 Customer Segmentation

K-Means clustering was applied on the RFM-D variables to identify distinct donor segments.

Cluster quality was evaluated using:

* Silhouette Score Analysis
* Cluster interpretation

Several behavioral groups were identified, including:

* Highly engaged benefactors
* Loyal benefactors
* Occasional benefactors
* At-risk benefactors
* Low-engagement benefactors

A high-value donor segment was selected as the target group.

---

## 📊 Statistical Profiling

A binary target variable (`best_cluster_flag`) was created to distinguish highly engaged benefactors from other donors.

Statistical hypothesis testing was performed to examine relationships between target group membership and:

* Gender
* Referral Source
* State Category

### Main Findings

* Website and Advertisement channels were strongly associated with high-value donors.
* Age showed a meaningful relationship with donor engagement.
* Tehran donors were slightly more represented within the target group.
* Gender showed only a weak practical effect.

---

## 🌳 Interpretable Machine Learning

Decision Tree models were used to generate interpretable IF-THEN rules describing the characteristics of highly engaged benefactors.

The extracted rules revealed that:

* Older benefactors are more likely to belong to the high-value segment.
* Digital acquisition channels (Website and Advertisements) play an important role.
* Geographic location has a smaller impact compared to age and acquisition channel.

---

## 📌 Technologies Used

* Python
* Pandas
* NumPy
* Scikit-Learn
* Matplotlib
* Seaborn
* Statistical Hypothesis Testing
* K-Means Clustering
* Decision Trees

---

## 💡 Business Impact

The project provides actionable recommendations for:

* Donor targeting
* Fundraising campaign optimization
* Customer profiling
* Marketing strategy development
* Donor retention and engagement

By combining behavioral segmentation, statistical analysis, and interpretable machine learning, the project demonstrates how data science can support more effective and evidence-based decision making in the nonprofit sector.
