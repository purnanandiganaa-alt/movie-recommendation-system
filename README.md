# Movie Recommendation System

A content-based movie recommendation system. Given a movie title, it suggests similar movies based on genre.

## How it works

- Uses the [MovieLens (small)](https://grouplens.org/datasets/movielens/) dataset — `movies.csv` and `ratings.csv`.
- Cleans the genre data (removes rows with no genres listed).
- Converts genres into numeric features using **TF-IDF vectorization**.
- Computes similarity between movies using **cosine similarity**.
- Given a movie title, returns the top N most similar movies.

## Example

```python
get_recommendations('jumanji', cosine_sim, movies, top_n=10)
```

## Stack

Python, pandas, scikit-learn (`TfidfVectorizer`, `cosine_similarity`)

## Notebook

See [`movie_recommendation.ipynb`](./movie_recommendation.ipynb) for the full code.
