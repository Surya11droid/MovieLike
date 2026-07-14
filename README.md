# MovieLike

MovieLike is a lightweight movie recommendation web app combining local TF-IDF similarity with TheMovieDB (TMDB) metadata and image lookups. It provides a FastAPI backend that serves movie details, TF-IDF recommendations from a local dataset, and TMDB-based genre recommendations, plus a Streamlit frontend for exploration and visualization.

## Features

- FastAPI backend serving:
  - Movie details (TMDB + local data)
  - TF-IDF based local recommendations
  - TMDB genre-based recommendations
- Streamlit frontend (`app1.py`) with:
  - Autocomplete search and suggestions
  - Home feed (trending / popular / top rated)
  - Movie details, rating and top review, and recommendation grids


## Repo structure

- `main.py` — FastAPI backend
- `app1.py` — Streamlit frontend
- `movies_metadata.csv`, `df.pkl`, `indices.pkl`, `tfidf_matrix.pkl`, `tfidf.pkl` — local dataset and precomputed TF-IDF resources
- `requirements.txt` — Python dependencies

## Requirements

- Python 3.9+
- TMDB API key (free from https://www.themoviedb.org/)

## Setup

1. Create and activate a virtual environment:

```bash
python -m venv .venv
# Windows
.venv\Scripts\activate
# macOS / Linux
source .venv/bin/activate
```

2. Install dependencies:

```bash
pip install -r requirements.txt
```

3. Create a `.env` file at the project root and add your TMDB key:

```env
TMDB_API_KEY=your_tmdb_api_key_here
```

4. Ensure the precomputed pickles are present (`df.pkl`, `indices.pkl`, `tfidf_matrix.pkl`, `tfidf.pkl`). If not, regenerate them from `movies_metadata.csv` using your preprocessing script (not included here).

## Running locally

Start the backend:

```bash
uvicorn main:app --reload
```

Start the Streamlit app (default expects local backend):

```bash
streamlit run app1.py
```

To point the frontend to a remote backend, set `API_BASE` environment variable before running Streamlit:

```bash
# Windows (PowerShell)
$env:API_BASE = "https://your-deployed-backend"
streamlit run app1.py
```

## Important Endpoints

- `GET /home?category=popular&limit=24` — TMDB home feed
- `GET /tmdb/search?query=<q>` — TMDB search
- `GET /movie/id/{tmdb_id}` — Movie details (TMDB + local rating + top review)
- `GET /recommend/genre?tmdb_id={id}&limit={n}` — Genre-based TMDB recommendations
- `GET /recommend/tfidf?title=<title>&top_n=10` — Local TF-IDF recommendations
- `GET /movie/search?query=<title>` — Bundle: details + TF-IDF + genre recs

## Troubleshooting

- "TMDB_API_KEY is not set" — create `.env` and restart the backend.
- Streamlit shows empty UI — ensure `uvicorn main:app` is running or set `API_BASE` environment variable.
- If images or posters don't appear, confirm network access to `image.tmdb.org` and that TMDB requests return usable poster paths.

## Contributing

Feel free to open issues or send PRs for UX improvements, better TF-IDF preprocessing, or additional recommendation signals.

## Credits

Developed by SURYA DUTTA.



## Screenshots

Below are example screenshots of the app. These images are saved under `assets/` as PNG files for better fidelity.

### Home Feed

![Home Feed](assets/home_feed.png)

### Movie Details (rating + review + overview)

![Movie Details](assets/movie_details.png)

### Recommendations Grid

![Recommendations](assets/recommendations.png)


