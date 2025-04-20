### 📦 Webhook Payload Specification

When a video finishes processing, a `POST` request is sent to the configured `WEBHOOK_URL`. The body of the request contains a JSON object with the following structure:

#### 🔹 `HistoryEntry`
```ts
{
  fileName: string;                 // Original input file name
  timestamp: string;                // ISO timestamp of processing completion
  durationSeconds: number;          // Total video duration in seconds
  outputPath: string;               // Final output file path
  inputSizeMb?: number;             // Input file size in megabytes (optional)
  outputSizeMb?: number;            // Output file size in megabytes (optional)
  status: "SUCCESS" | "FAILED";     // Processing status
  errorMessage?: string;            // Error message if status is FAILED (optional)
  metadata?: EnrichedVideoMetadata; // Metadata result (optional)
}
```

#### 🔹 `EnrichedVideoMetadata`
Depending on the content type, this can be one of the following:

##### 📽️ Movie
```ts
{
  title: string;
  year?: number;
  tmdb?: TMDBMovieMetadata;
}
```

##### 📺 TV Series Episode
```ts
{
  title: string;
  season: number;
  episode: number;
  tmdb?: TMDBSeriesMetadata;
}
```

#### 🔹 `TMDBMovieMetadata`
```ts
{
  id: number;
  poster_path: string;
  adult: boolean;
  overview: string;
  release_date: string;
  genre_ids: number[];
  genres: string[];
  original_title: string;
  original_language: string;
  title: string;
  backdrop_path: string;
  popularity: number;
  vote_count: number;
  video: boolean;
  vote_average: number;
}
```

#### 🔹 `TMDBSeriesMetadata`
```ts
{
  id: number;
  adult: boolean;
  name: string;
  first_air_date: string;
  backdrop_path: string;
  genre_ids: number[];
  genres: string[];
  origin_country: string[];
  original_language: string;
  original_name: string;
  overview: string;
  poster_path: string;
  popularity: number;
  vote_count: number;
  vote_average: number;
}
```

---

### Example (Movie)
```json
{
  "fileName": "inception.mkv",
  "timestamp": "2025-04-20T15:32:45.000Z",
  "durationSeconds": 8880,
  "outputPath": "/media/converted/inception.mp4",
  "inputSizeMb": 1400,
  "outputSizeMb": 1100,
  "status": "SUCCESS",
  "metadata": {
    "title": "Inception",
    "year": 2010,
    "tmdb": {
      "id": 27205,
      "poster_path": "/poster.jpg",
      "adult": false,
      "overview": "A thief who steals corporate secrets...",
      "release_date": "2010-07-15",
      "genre_ids": [28, 878, 12],
      "genres": ["Action", "Science Fiction", "Adventure"],
      "original_title": "Inception",
      "original_language": "en",
      "title": "Inception",
      "backdrop_path": "/backdrop.jpg",
      "popularity": 80.0,
      "vote_count": 31000,
      "video": false,
      "vote_average": 8.3
    }
  }
}
```

### Example (Series Episode)
```json
{
  "fileName": "breaking.bad.s01e01.mkv",
  "timestamp": "2025-04-20T15:35:00.000Z",
  "durationSeconds": 3000,
  "outputPath": "/media/converted/breaking.bad.s01e01.mp4",
  "inputSizeMb": 700,
  "outputSizeMb": 600,
  "status": "SUCCESS",
  "metadata": {
    "title": "Breaking Bad",
    "season": 1,
    "episode": 1,
    "tmdb": {
      "id": 1396,
      "adult": false,
      "name": "Breaking Bad",
      "first_air_date": "2008-01-20",
      "backdrop_path": "/series-backdrop.jpg",
      "genre_ids": [18],
      "genres": ["Drama"],
      "origin_country": ["US"],
      "original_language": "en",
      "original_name": "Breaking Bad",
      "overview": "A high school chemistry teacher turned methamphetamine producer...",
      "poster_path": "/series-poster.jpg",
      "popularity": 100.5,
      "vote_count": 15000,
      "vote_average": 9.5
    }
  }
}
```