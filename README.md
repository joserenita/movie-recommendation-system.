# Recommendation System — Movie Recommender

## Overview
This project builds a Content-Based Movie Recommendation Engine using TF-IDF Feature Extraction and Cosine Similarity to compute item-item similarity matrices.

---

## Performance & Sanity Check Output

### Sample Input: *The Dark Knight* (Genres: Action, Crime, Drama, Superhero)

| Rank | Recommended Movie | Genres | Similarity Score |
| :--- | :--- | :--- | :--- |
| **1** | Avengers: Endgame | Action Adventure Sci-Fi Superhero | 0.5185 |
| **2** | Inception | Action Sci-Fi Thriller Mystery | 0.2831 |
| **3** | Interstellar | Adventure Drama Sci-Fi Space | 0.2112 |

---

## Interview Questions & Answers

### 1. Collaborative Filtering vs. Content-Based Filtering?
* **Collaborative Filtering:** Recommends items based on user behavior and interactions (e.g., *"Users who watched X also watched Y"*). It relies on user-item interaction matrices rather than item metadata.
* **Content-Based Filtering:** Recommends items by matching item attributes (e.g., genres, descriptions) with a user's target profile or an input item's features.

### 2. What is the Cold-Start Problem?
The cold-start problem occurs when a recommendation system cannot make reliable inferences due to a lack of historical data:
* **New User Cold Start:** Occurs when a new user joins, and the system has no prior ratings or interaction history to generate personalized recommendations.
* **New Item Cold Start:** Occurs when a new item is added to the catalogue without any interactions/reviews, preventing collaborative filtering models from recommending it.

### 3. How would you evaluate a recommender system?
* **Offline Metrics:** Precision@K, Recall@K, Mean Average Precision (MAP), and Normalized Discounted Cumulative Gain (NDCG) for ranking accuracy.
* **Online Metrics:** Click-Through Rate (CTR), Conversion Rate, and User Engagement Duration measured via A/B testing.
* **Qualitative Factors:** Novelty, Diversity (preventing echo chambers), and Coverage across the catalog.
