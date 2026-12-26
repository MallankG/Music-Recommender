# Spotify Music Recommendation System

A Jupyter notebook that pulls songs from a Spotify playlist, looks at their audio features, and recommends similar songs.

## What it does

- **Gets playlist data**: reads the tracks of a playlist through the Spotify Web API (with the `spotipy` library) and builds a table of song name, artists, album, release date and popularity.
- **Audio features**: Spotify gives each song scores like danceability, energy, valence (how happy it sounds), tempo, acousticness, instrumentalness, liveness and speechiness. The notebook adds these to the table.
- **Charts**: popularity spread, danceability vs energy, most danceable tracks, and a heatmap of how the features relate to each other.
- **Spotify's own recommendations**: from seed tracks or seed genres, plus artist details (top tracks, related artists).
- **My own recommenders**:
  - *Content-based*: scale the audio features to 0-1 (Min-Max scaling), then find the closest songs with cosine similarity (a score of how alike two lists of numbers are).
  - *Hybrid*: mix that similarity score with a popularity score that favours newer releases. `alpha` sets the balance between the two.

## Stack

Python, Jupyter, spotipy, pandas, NumPy, scikit-learn, matplotlib, seaborn, python-dotenv.

## Setup

1. Create an app in the [Spotify Developer Dashboard](https://developer.spotify.com/dashboard) and add a redirect URI (the notebook's default is `http://127.0.0.1:9090/callback`).
2. Install the packages:
   ```bash
   pip install -r requirements.txt
   ```
3. Make a `.env` file next to the notebook:
   ```
   SPOTIFY_CLIENT_ID=your_client_id
   SPOTIFY_CLIENT_SECRET=your_client_secret
   # optional, defaults to http://127.0.0.1:9090/callback
   SPOTIFY_REDIRECT_URI=your_redirect_uri
   ```
4. Start Jupyter and open `MusicRecommendation.ipynb`:
   ```bash
   jupyter notebook
   ```
5. Run the first cell. It opens a Spotify login page. After you log in, paste the URL you were sent to back into the notebook. Then run the rest of the cells in order.

Note: in late 2024 Spotify limited some Web API endpoints (recommendations, audio features, related artists) for new apps. With a newly created app, those cells may return errors.

## Project structure

- `MusicRecommendation.ipynb`: all the code (login, data, charts, recommenders)
- `requirements.txt`: Python packages
- `.gitignore`: keeps `.env`, the Spotify token cache and other local files out of git

## Why

I wanted to see how a music app could suggest songs I would like, and to build that logic myself from the audio features instead of only calling Spotify's built-in recommendations.

## What I learned

- Logging in to a user's Spotify account with OAuth (the "log in and approve" flow) using `SpotifyOAuth`.
- Keeping API keys out of code with a `.env` file and `python-dotenv`.
- Building a content-based recommender with Min-Max scaling and cosine similarity.
- Mixing two scores (similarity and time-weighted popularity) into one hybrid score with a single weight.
- Handling API errors and missing data (removed tracks, empty results, expired tokens) without crashing the notebook.

## License

MIT License with Claude Restriction. See [LICENSE](LICENSE).
