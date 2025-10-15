# Hybrid-News-Article-Recommender-System
The Project titled 'Hybrid News Article Recommender System', is essentially a recommender system model which is based on foundations of domains including Machine Learning, Text Mining and Recommendation Systems. 

# Hybrid News Article Recommender System

## 📖 Project Overview

This project is a comprehensive implementation of a **Hybrid Recommender System** designed to suggest news articles to users.

The system leverages both the textual content of the articles and simulated user interaction patterns to provide personalized recommendations. It begins with a deep dive into text mining techniques to process and understand the news data, builds several recommendation models, and concludes with a quantitative evaluation and comparison of their performance.

---

## ✨ Features

This project is in a structured and sequential manner, covering the entire pipeline of building a recommender system:

1.  **Text Mining & Preprocessing:**
    * **Data Cleaning:** Removal of punctuation, stop words, and application of stemming.
    * **Feature Extraction:** Conversion of text into numerical vectors using **TF-IDF**[cite: 50].
    * **Topic Modeling:** Application of **Latent Dirichlet Allocation (LDA)** to discover 10 abstract topics from the news corpus.

2.  **Recommendation Models:**
    * **Content-Based Recommender:** Suggests articles based on textual similarity (cosine similarity of TF-IDF vectors)[cite: 50].
    * **Collaborative Filtering Recommender (Baseline):** A simple item-based model built on simulated user-article interaction data[cite: 49].
    * **Hybrid Recommender:** A model that combines the outputs of the content-based and collaborative filtering systems[cite: 52].
    * **Advanced Model (SVD):** An improved model using **Singular Value Decomposition (SVD)**, a powerful matrix factorization technique, to handle data sparsity and uncover latent factors.

3.  **Evaluation & Visualization:**
    * **Performance Metrics:** The models are evaluated using **Precision** and **Recall** to quantitatively measure their effectiveness.
    * **Visualizations:** Includes **word clouds** for topic representation and an advanced **t-SNE plot** to visualize article clusters based on their content.

---

## 🛠️ Technologies Used

* **Programming Language:** Python
* **Libraries:**
    * `Pandas` & `NumPy` for data manipulation
    * `NLTK` & `Scikit-learn` for text preprocessing, TF-IDF, LDA, and SVD
    * `Matplotlib` & `Seaborn` for data visualization
    * `WordCloud` for generating tag clouds

---

## 🚀 How to Run

1.  **Clone the repository:**
    ```bash
    git clone [https://github.com/your-username/your-repository-name.git](https://github.com/your-username/your-repository-name.git)
    ```
2.  **Open in Google Colab:**
    * Upload the `.ipynb` file to your Google Drive and open it with Colab.
    * Alternatively, click the "Open in Colab" badge at the top of the notebook on GitHub.
3.  **Kaggle API Key:**
    * The notebook requires a `kaggle.json` API key to download the "All the News" dataset. Follow the instructions in the notebook to upload your key.
4.  **Run All Cells:**
    * Execute the notebook cells in sequential order.

---

## 📊 Results and Analysis

A key finding of this project was the performance difference between simple and advanced recommendation models.

* **Baseline Model:** The initial item-based collaborative filtering model performed poorly due to data sparsity, achieving a **Precision of 0.0030** and a **Recall of 0.0084**.

* **SVD Model:** By implementing a more robust latent factor model using SVD, we were able to better generalize user preferences. This resulted in a significantly improved **Precision of 0.0084** and **Recall of 0.0222**.

**Conclusion:** The analysis clearly demonstrates that for sparse datasets, model-based techniques like SVD are far more effective than simpler memory-based methods. This project successfully showcases the end-to-end process of building, evaluating, and improving a recommender system.
