# 🎥 AI-Powered Metadata Enrichment

MP4 Conversion Hub includes an optional feature to automatically enrich your video files with accurate metadata using **Google Gemini AI** and **The Movie Database (TMDB)**.

This document explains how it works, how to configure it, and what kind of metadata is generated.

---

## 🧠 Step 1: AI Classification with Gemini

When a video file is detected, and the antivirus scanner is passed, Google Gemini is used to **analyze the filename** and **classify** it as one of the following types:

- 📽️ **Movie**
- 📺 **TV Series Episode**

Google Gemini uses the filename (e.g., `inception.mkv` or `breaking.bad.s01e01.mkv`) and other heuristics to determine the most likely content type and extract fields like:

- `title`
- `season` and `episode` (for TV shows)
- `year` (for movies)

---

## 🎬 Step 2: Metadata Enrichment via TMDB

Once classified, the app queries the **TMDB API** to fetch accurate and structured metadata, including:

| Field             | Description |
|------------------|-------------|
| `title`          | Official movie or series name |
| `overview`       | Plot description |
| `genres`         | List of genre names |
| `release_date` / `first_air_date` | Premiere date |
| `vote_average`   | Average rating |
| `poster_path`    | Image URL for poster |
| `backdrop_path`  | Image URL for background |
| `original_language` | Original language |
| `popularity`     | Popularity index on TMDB |

This data is merged with the Gemini classification result and stored in a `.nfo` file alongside the converted MP4.

---

## 🧾 Output `.nfo` Example

For a movie:
```json
{
  "title": "Inception",
  "year": 2010,
  "tmdb": {
    "id": 27205,
    "overview": "A thief who steals corporate secrets...",
    "genres": ["Action", "Science Fiction"],
    "release_date": "2010-07-15",
    "poster_path": "/poster.jpg",
    "vote_average": 8.3,
    "original_language": "en"
  }
}
```

For a series episode:
```json
{
  "title": "Breaking Bad",
  "season": 1,
  "episode": 1,
  "tmdb": {
    "id": 1396,
    "overview": "A high school chemistry teacher turned methamphetamine producer...",
    "genres": ["Drama"],
    "first_air_date": "2008-01-20",
    "poster_path": "/series-poster.jpg",
    "vote_average": 9.5,
    "original_language": "en"
  }
}
```

---

## ⚙️ Configuration

To enable metadata enrichment, define the following variables in your `.env` file:

```env
GEMINI_API_KEY=your-gemini-api-key
GEMINI_MODEL=gemini-2.0-flash
TMDB_API_KEY=your-tmdb-api-key
LANGUAGE=es-ES
```

- `GEMINI_API_KEY`: Required for classification.
- `TMDB_API_KEY`: Required to retrieve metadata.
- `LANGUAGE`: Used to localize the TMDB metadata.

Supported Gemini models:
- `gemini-1.0-pro`
- `gemini-1.5-pro`
- `gemini-1.5-flash`
- `gemini-2.0-pro`
- `gemini-2.0-flash`
- `gemini-pro` (legacy)

---

## 📚 Related Links

- [Gemini API by Google](https://ai.google.dev/)
- [TMDB Developer Portal](https://developer.themoviedb.org/)
- [Example `.env` configuration](./MP4_Conversion_Hub_Config_Reference.md)