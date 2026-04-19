# Movie Recommender System

This project is a Flask-based web application that recommends movies based on a given movie title. It uses natural language processing and cosine similarity on movie tags to find contextually and visually similar movies. It also provides features to filter the recommended movies by genre and includes movie posters fetched from The Movie Database (TMDb).

---

## 🛠 Tech Stack

- **Backend / Web Framework**: Python, Flask
- **Data Processing / Machine Learning**: Pandas, NumPy, Scikit-learn (CountVectorizer, Cosine Similarity)
- **External APIs**: TMDb API (via `requests` library) for fetching movie posters
- **Frontend**: HTML / CSS (Jinja templates)

---

## 🚀 Core Functionalities

1. **Content-Based Filtering Recommendation**: Recommends movies by vectorizing movie "tags" using `CountVectorizer` and calculating the `cosine_similarity` between movies.
2. **Genre Filtering**: After retrieving top recommendations, users can optionally filter these recommendations by specific genres.
3. **Poster Fetching System**: An automated script (`fetch_posters_to_csv.py`) hits the TMDb API to fetch and cache movie posters. The posters are stored alongside movie data in a CSV file, skipping the need for API calls during runtime.
4. **Interactive Web Interface**: A web UI powered by Flask where users can search for a movie, apply genre filters, and see recommended movie covers and titles in real-time.

---

## ⚙️ Functions Overview

### `app.py`
- `home()`: Flask route for `/` that processes GET and POST requests. Handles user inputs form data (`movie_name` and `genre`), fetches recommendations, processes genre filtering, and serves the `index.html` template.

### `recommender.py`
- `recommend_with_posters(movie_title, top_n=10)`: Retrieves the top `N` recommendations using precomputed cosine similarity matrix algorithms. Returns a list containing dictionaries of movie titles, poster URLs, and similarity scores.
- `filter_by_genre(recommendations, genre)`: Filters the previously generated movie recommendations dictionary list based on string matching against pre-compiled genre tags.
- `get_all_titles(limit=None)`: Returns a unique sorted alphabetical list of movie titles to supply the front-end datalist/dropdowns for easy access.

### `fetch_posters_to_csv.py`
- `fetch_poster(tmdb_id, session)`: Executes an HTTP GET request to TMDb API querying a movie ID to obtain the poster path and constructs the complete URL.
- `main()`: Reads the original `refined_df.csv` file, iterates across tracking processed items with a runtime cache, calls `fetch_poster` with a rate limit delay, and finally exports the updated dataset to `refined_with_posters.csv`.

---

## 📦 Package Requirements

The required third-party packages are:
- `flask`
- `pandas`
- `numpy`
- `scikit-learn`
- `requests`

---

## 🔧 Setup Guide

Follow the steps below to run this project in your local development environment:

### 1. Prerequisites
Make sure you have **Python 3.x** installed. We highly recommend using a virtual environment to avoid conflicts.

### 2. Clone/Load the Directory
Navigate to the root directory `Project` in your terminal.
```bash
cd path/to/Project_fl/Project
```

### 3. Setup Virtual Environment (Optional but Recommended)
```bash
python -m venv venv

# For Windows:
venv\Scripts\activate

# For Mac/Linux:
source venv/bin/activate
```

### 4. Install Dependencies
```bash
pip install -r requirements.txt
```

### 5. Obtain Data Files
Ensure that you have the source CSV files:
- `refined_with_posters.csv` (Highly required for runtime)
- `refined_df.csv` (Required only if rebuilding posters)

*Note: If `refined_with_posters.csv` does not exist or lacks posters, you can run the fetch poster crawler first:*
```bash
python fetch_posters_to_csv.py
```

### 6. Run the application
Start the Flask development server:
```bash
python app.py
```

### 7. Access in Browser
Once running, you should be able to view the app directly in your browser at:
`http://127.0.0.1:5000` or `http://localhost:5000`
