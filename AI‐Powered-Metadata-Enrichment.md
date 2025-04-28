# 🎥 AI-Powered Metadata Enrichment

MP4 Conversion Hub includes an optional feature to automatically enrich your video files with accurate metadata using **Google Gemini AI** and **The Movie Database (TMDB)**.

---

## 🧠 How it works

When a new video file is detected:

1. Google Gemini is prompted with a smart query based on the filename (e.g., inception.mkv, breaking.bad.s01e01.mkv).

2. Gemini analyzes the filename and context to determine if the file is a Movie or a TV Series episode, and extracts its title, season, episode, and year when applicable.

3. Using the extracted information, the app queries The Movie Database (TMDB) to retrieve:
   - Official titles
   - Plot overviews
   - Genres
   - Release dates
   - Ratings
   - Poster and background images

4. The combined metadata is saved in .nfo files and image assets, which are essential for systems like Jellyfin and Plex to automatically scrape and organize your library.

---

## 📂 Resulting Folder Structure

After processing, your videos, metadata, and posters are organized into a clean and Jellyfin-ready structure:
```
📂 input        # Shared with SFTP and MP4 Hub (input files go here)
📂 output       # Shared with Jellyfin and MP4 Hub
    📄 history.json
    📂 movies
    └── 📂 Gladiator (2000)
        📄 Gladiator.2000.mp4
        📄 Gladiator.2000.nfo
        📄 Gladiator.2000-poster.jpg
    📂 series
    └── 📂 Breaking Bad
        📄 tvshow.nfo                     # Metadata for the entire series
        📄 poster.jpg                     # Poster for the entire series
        📂 Season 01
            📄 season01.nfo               # Metadata for Season 1
            📄 season01-poster.jpg        # Poster for Season 1
            📄 BreakingBad.S01E01.mp4
            📄 BreakingBad.S01E01.nfo
            📄 BreakingBad.S01E01-poster.jpg
            📄 BreakingBad.S01E02.mp4
            📄 BreakingBad.S01E02.nfo
            📄 BreakingBad.S01E02-poster.jpg
        📂 Season 02
            📄 season02.nfo
            📄 season02-poster.jpg
            📄 BreakingBad.S02E01.mp4
            📄 BreakingBad.S02E01.nfo
            📄 BreakingBad.S02E01-poster.jpg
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