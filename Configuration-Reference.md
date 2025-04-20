
# MP4 Conversion Hub – Configuration Reference

This document contains a complete reference of environment variables used to configure the MP4 Conversion Hub application.

---

## 🔐 Authentication

| Variable              | Default     | Description |
|-----------------------|-------------|-------------|
| `ADMIN_USER`          | `admin`     | Username for accessing the web interface. |
| `ADMIN_PASSWORD`      | `changeme`  | Password for the web interface. Change it in production! |

---

## 🖥️ Proxy & CORS

| Variable              | Default | Description |
|-----------------------|---------|-------------|
| `TRUST_PROXY`         | `false` | If you're behind a proxy (e.g., Nginx, Docker bridge), specify its IP or CIDR. Use `false` if not behind a proxy. |
| `CORS_ALLOWED_ORIGINS`| `*`     | Comma-separated list of origins allowed for CORS. Use `*` to allow all origins. |

---

## 🎞️ Video Processing

| Variable                 | Default     | Description |
|--------------------------|-------------|-------------|
| `CONCURRENCY`            | `1`         | Number of concurrent video conversion jobs. Increase to utilize more CPU. |
| `VIDEO_ENCODING_PRESET` | `ultrafast` | FFmpeg encoding speed preset. Valid values: `ultrafast`, `superfast`, `fast`, `medium`, `slow`, etc. |
| `VIDEO_CRF`              | `28`        | Constant Rate Factor for video quality. Lower means higher quality. Range: 0–51. Recommended: 18–28. |

---

## 🚦 Rate Limiting

### General Rate Limit

| Variable                             | Default | Description |
|--------------------------------------|---------|-------------|
| `GENERAL_RATE_LIMIT_MAX_ATTEMPTS`   | `100`   | Max requests per IP before rate limiting is triggered. |
| `GENERAL_RATE_LIMIT_COOLDOWN_MINUTES`| `1`     | Cooldown period (minutes) after hitting general limit. |

### Upload Rate Limit

| Variable                              | Default | Description |
|---------------------------------------|---------|-------------|
| `UPLOAD_RATE_LIMIT_MAX_ATTEMPTS`     | `5`     | Max upload requests before cooldown applies. |
| `UPLOAD_RATE_LIMIT_COOLDOWN_MINUTES` | `1`     | Cooldown period (minutes) for uploads. |
| `UPLOAD_SIZE_LIMIT_MB`               | `3000`  | Max allowed upload file size in megabytes. |

### Authentication Rate Limit

| Variable                              | Default | Description |
|---------------------------------------|---------|-------------|
| `AUTH_RATE_LIMIT_MAX_ATTEMPTS`       | `3`     | Max failed login attempts before cooldown. |
| `AUTH_RATE_LIMIT_COOLDOWN_MINUTES`   | `5`     | Cooldown period (minutes) for failed login attempts. |

---

## 🤖 AI-based Metadata Enrichment

| Variable         | Default              | Description |
|------------------|----------------------|-------------|
| `GEMINI_API_KEY` | —                    | Google Gemini API key. Required for AI-based metadata classification. |
| `TMDB_API_KEY`   | —                    | TMDB (The Movie Database) API key. Used for enriching movie/series metadata. |
| `LANGUAGE`       | `en-US`              | Preferred language for metadata from Gemini and TMDB. |
| `GEMINI_MODEL`   | `gemini-2.0-flash`   | Gemini model to use. Supported values: `gemini-1.0-pro`, `gemini-1.5-pro`, `gemini-1.5-flash`, `gemini-2.0-pro`, `gemini-2.0-flash`, `gemini-pro`. |

---

## 🔔 Webhooks

| Variable         | Default | Description |
|------------------|---------|-------------|
| `WEBHOOK_URL`    | —       | If set, a POST request with detailed processing results will be sent to this URL after every video job. |

---

## 📄 Example `.env` File

```env
# Authentication
ADMIN_USER=admin
ADMIN_PASSWORD=changeme

# Proxy & Networking
TRUST_PROXY=false
CORS_ALLOWED_ORIGINS=*

# Video Conversion
CONCURRENCY=1
VIDEO_ENCODING_PRESET=ultrafast
VIDEO_CRF=28

# Uploads
UPLOAD_SIZE_LIMIT_MB=3000
UPLOAD_RATE_LIMIT_MAX_ATTEMPTS=5
UPLOAD_RATE_LIMIT_COOLDOWN_MINUTES=1

# Authentication Rate Limits
AUTH_RATE_LIMIT_MAX_ATTEMPTS=3
AUTH_RATE_LIMIT_COOLDOWN_MINUTES=5

# General Rate Limits
GENERAL_RATE_LIMIT_MAX_ATTEMPTS=100
GENERAL_RATE_LIMIT_COOLDOWN_MINUTES=1

# AI Metadata Enrichment
GEMINI_API_KEY=your-gemini-api-key
TMDB_API_KEY=your-tmdb-api-key
GEMINI_MODEL=gemini-2.0-flash
LANGUAGE=es-ES

# Webhooks
WEBHOOK_URL=https://your-service.com/webhook-endpoint
```