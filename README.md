# 🎧 Moosic — Machine Learning Playlist Generator (Spotify Case Study)

### A Case Study on Automating Playlist Creation using Unsupervised Learning

---

## 📘 Project Overview

**Moosic** is a data-driven initiative that explores how **Machine Learning** can replace manual playlist curation.  
Using **Spotify’s audio feature dataset (5,000 songs)**, we applied **unsupervised learning (K-Means Clustering + PCA)** to automatically group similar songs into cohesive playlists — just like how a human curator might!

This project demonstrates how data science can scale creativity, blending art and algorithms.

---

## 🎯 Objectives

- Automatically **cluster songs into playlists** based on audio features  
- Evaluate whether machine-generated playlists are **cohesive and human-like**
- Test if Spotify’s features (e.g., danceability, energy, tempo) can identify “similar songs” effectively

---

## 💡 Key Features Used

After analyzing feature correlations, we selected five features with minimal redundancy and strong musical meaning:

| Feature | Description |
|----------|--------------|
| `danceability` | How suitable a track is for dancing |
| `energy` | Intensity and activity of a track |
| `speechiness` | Presence of spoken words (e.g., rap vs melody) |
| `instrumentalness` | Likelihood that a track is instrumental |
| `tempo` | Speed of the song in beats per minute (BPM) |

---

## 🧠 Machine Learning Pipeline

1. **Data Preprocessing**
   - Cleaned column names and missing values
   - Scaled features using `MinMaxScaler` (due to varied ranges like tempo/loudness)
   - Removed correlated features

2. **Dimensionality Reduction**
   - Applied **PCA** (Principal Component Analysis) to remove noise and visualize data in 2D

3. **Clustering**
   - Performed **K-Means** with different `k` values
   - Evaluated using **Silhouette Score** and **Inertia (Elbow Method)**
   - Found **35 clusters** as the best trade-off between quality and playlist size (50–250 songs per cluster)

4. **Labeling & Insights**
   - Each cluster represents a distinct **mood or genre**
   - Cluster names were manually labeled based on centroid feature patterns (e.g., *High Energy Party Mix*, *Acoustic Calm*, *Lo-Fi Chill*)

---

## 📊 Visualizations

### 1. Correlation Heatmap
Shows how features relate — helped select 5 key attributes.

![Correlation Heatmap](images/correlation_heatmap.png)

### 2. PCA Scatter Plot
Visualizes how songs group across two principal components.

![PCA Scatter](images/pca_scatter.png)

### 3. Silhouette Score Plot
Identifies optimal number of clusters based on cohesion.

![Silhouette Plot](images/silhouette_score.png)

### 4. Songs per Cluster
Bar chart showing how evenly songs were distributed.

![Songs per Cluster](images/cluster_distribution.png)

### 5. Cluster Radar Charts
Each cluster’s average feature values visualized as a “mood fingerprint”.

![Cluster Radar](images/cluster_radar.png)

---

## 🗂️ Files Included

| File | Description |
|------|--------------|
| `moosic_case_study.ipynb` | Complete Jupyter Notebook for analysis |
| `songs_raw.csv` | Original 5,000-song dataset before preprocessing |
| `songs_clustered.csv` | Final clustered dataset with mood labels |
| `images/` | All visualization charts (PCA, heatmap, radar, etc.) |
| `README.md` | This documentation file |

---

## 🧩 Results

- **35 clusters (playlists)** created
- Each playlist groups **50–250 songs**
- Clear genre/mood separation:
  - Cluster 0 → *Indie Chill*
  - Cluster 8 → *Electro Funk*
  - Cluster 19 → *Classical Calm*
  - Cluster 31 → *Chill Pop*
- Demonstrates that machine learning can emulate **human curation** effectively

---

## 🔗 Future Work

- Integrate with **Spotify API** to:
  - Fetch song URIs automatically  
  - Create and publish playlists programmatically  
  - Allow users to **listen** and **rate playlist quality**
- Test with user feedback to refine clusters
- Explore advanced models like **DBSCAN** or **Gaussian Mixtures**

---

## 🏁 Conclusion

Moosic proves that **unsupervised learning can bring structure to creativity**.  
With minimal human input, we successfully grouped thousands of songs into meaningful playlists — showing that data can indeed dance!

---
