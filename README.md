# Movie Recommendation System

A Machine Learning based Movie Recommendation System that suggests movies using **TF-IDF similarity** and **genre-based recommendations**.

The project consists of:

- **FastAPI backend** for recommendation logic
- **Streamlit frontend** for interactive UI
- **TMDB API integration** for posters, movie details, and trending movies

---
# Features

- Movie details page (poster, genres, overview)
- Content-based recommendation using TF-IDF
- Genre-based recommendations using TMDB discover API
- Trending / Popular / Top Rated movie feeds
- Interactive frontend with Streamlit
- Fast backend API using FastAPI + Uvicorn

---
# User Interface
- Home page feed (trending movies, top rated, upcoming)
![App Interface](assets/UI1.png)

- Search page
![Search Results](assets/UI2.png)

- Movie details page
![Movie Details](assets/details.png)

---

# Recommendation Techniques

## 1. TF-IDF Content Based Filtering

The system uses TF-IDF vectorization on movie metadata to compute similarity between movies.

Steps:

1. Convert movie descriptions into TF-IDF vectors
2. Compute cosine similarity between movies
3. Recommend movies with highest similarity scores

Stored artifacts:

- tfidf.pkl
- tfidf_matrix.pkl
- indices.pkl

![Similarity based on TF-IDF](assets/tf-idf_similar.png)
---

## 2. Genre Based Recommendation

Using TMDB discover API:

1. Get the movie's genres
2. Select the primary genre
3. Discover popular movies in that genre

![Genre Based](assets/genre_based.png)

---

# Installation

Clone the repository

```bash
git clone https://github.com/dark-wizard-zeref/Movie-Recommendation
cd Movie-Recommendation
```

Create virtual environment

```bash
python -m venv venv
source venv/bin/activate  # On Windows: venv\Scripts\activate
```

Install the required dependencies

```bash
pip install -r requirements.txt
```


---

# Environment Variables

Create a `.env` file in the root directory.
```bash
TMDB_API_KEY = "your_tmdb_api_key_here"
```


You can get a TMDB API key from:

https://www.themoviedb.org/settings/api

---

# Running the Backend

Run FastAPI server
```bash
uvicorn main:app --reload
```

---
# Running the Frontend

Run Streamlit app
```bash
streamlit run app.py
```
---
# Output
Returns:

- movie details
- TF-IDF recommendations
- genre recommendations

---

# Tech Stack

### Backend

    FastAPI
    Uvicorn
    HTTPX

### Machine Learning

    Scikit-learn
    TF-IDF Vectorization
    Cosine Similarity

### Frontend

    Streamlit

### API

    TMDB (The Movie Database)

---
#### Built as a Machine Learning portfolio project to demonstrate:

- Machine learning recommendation systems
- API development with FastAPI
- full-stack ML application
- content-based filtering