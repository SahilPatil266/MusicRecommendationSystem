# Music Recommendation System

A small Flask web app that takes a Spotify playlist link and suggests 5, 10, 15 or 20 similar songs. Suggestions come
from a bundled dataset of 34,250 tracks. This was a group project.

> **It may not run with a new Spotify app.** On 27 November 2024 Spotify
> [closed the Audio Features endpoint](https://developer.spotify.com/blog/2024-11-27-changes-to-the-web-api) to new apps
> and to those without extended access. This app calls that endpoint for every playlist, so the request fails if your
> credentials do not have access.

## How it works

1. The app reads the songs in your playlist from the Spotify Web API.
2. It keeps the ones that also appear in the bundled dataset and adds their audio features into one playlist profile.
3. It compares that profile with every other song using cosine similarity.
4. It shows the closest matches, with links to Spotify.

The comparison uses 12 features: danceability, energy, loudness, speechiness, acousticness, instrumentalness, liveness,
valence, tempo, key, mode and duration.

## Setup

You need Python 3 and a client ID and secret from the
[Spotify developer dashboard](https://developer.spotify.com/dashboard).

```bash
git clone https://github.com/SahilPatil266/MusicRecommendationSystem.git
cd MusicRecommendationSystem
pip install flask spotipy pandas scikit-learn textblob
```

Put your own client ID and secret in `recommendation_app/application/features.py`. Do not commit them.

## Run

Start the app from inside `recommendation_app`, because it loads the data by relative path:

```bash
cd recommendation_app
flask --app application run
```

Open http://127.0.0.1:5000, paste a full playlist link such as `https://open.spotify.com/playlist/...`, and choose how
many songs you want. The page asks for a playlist ID, but the code needs the whole link.

`extraction.py` is a separate practice script that prints the audio features of one playlist. The app does not use it.

## Files

| Path | Contents |
|---|---|
| `extraction.py` | Standalone Spotify API example |
| `recommendation_app/application/routes.py` | Web pages and form handling |
| `recommendation_app/application/features.py` | Reads a playlist from Spotify |
| `recommendation_app/application/model.py` | Similarity calculation |
| `recommendation_app/application/templates/`, `static/` | HTML and CSS |
| `recommendation_app/data1/allsong_data.csv` | Track names, artists, links and raw audio features |
| `recommendation_app/data1/complete_feature.csv` | The 12 features used for matching |

## Limitations

- **Song length dominates the results.** Duration is stored in raw milliseconds while most other features are between 0
  and 0.2. In a check with 20 random 20-song playlists, leaving duration out changed almost the entire top 40.
  Scaling every feature to the same range is the most useful next fix.
- Playlist songs that are not in the dataset are ignored. If none match, the app still shows songs, but they mean
  nothing.
- Only the first 100 songs of a playlist are read.
- Quality was never measured against listening data or user ratings.
- With Spotify replaced by a stand-in, the pages and recommendation step ran on Python 3.15 with Flask 3.1.3 and pandas
  3.1.2. The live Spotify step was not tested.

## Credits

The approach follows these articles, which are also linked from the app's About page:

- [Extracting song data from the Spotify API using Python](https://cameronwwatts.medium.com/extracting-song-data-from-the-spotify-api-using-python-b1e79388d50)
- [Building a song recommendation system with Spotify](https://medium.com/@enjui.chang/part-iii-building-a-song-recommendation-system-with-spotify-cf76b52705e7)
- [Deploying a Spotify recommendation model with Flask](https://towardsdatascience.com/deploying-a-spotify-recommendation-model-with-flask-20007b76a20f)
