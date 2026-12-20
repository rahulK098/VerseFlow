# VerseFlow

> Upload a song and generate multiple ready-to-post Shorts and lyric videos in parallel, using open-source AI and FFmpeg-based rendering.

**Status:** in progress. Every pipeline stage below has a first implementation; end-to-end testing and the V1 checklist are next.

The default setup runs entirely on your own machine with open-source models: no paid AI APIs, and about €4 a month if hosted.

## How it works

A song goes in through the browser (or a URL), and a chain of Celery tasks turns it into videos:

| Stage | What it does | Built with |
|---|---|---|
| Ingest | Accepts an upload, or downloads audio from a URL | FastAPI, yt-dlp |
| Vocal isolation | Separates the vocals so transcription hears the lyrics, not the band | Demucs |
| Transcription | Lyrics with word-level timestamps | faster-whisper (WhisperX optional) |
| Beats | Tempo and beat positions for beat-synced cuts | librosa |
| Mood and highlights | Genre, mood and the best moments to clip | Local LLM through Ollama by default; cloud providers optional |
| Footage | Background clips matched to the mood | Pexels, Pixabay, Coverr, NASA or local files |
| Captions | Karaoke-style word-by-word subtitles | ASS subtitles |
| Render | 1080×1920 Shorts and lyric videos | FFmpeg |

Jobs, progress and exports are served by a FastAPI backend and shown in a Next.js dashboard.

## Quick start

Requires Docker.

```bash
git clone https://github.com/rahulK098/VerseFlow.git && cd VerseFlow

# Create a .env file with your configuration
# (docker-compose.yml lists every variable it reads)

docker compose up --build
```

| Service | Address |
|---|---|
| Dashboard | http://localhost:3000 |
| API docs | http://localhost:8000/docs |
| MinIO console | http://localhost:9001 |

Optional monitoring (Flower and Redis Commander): `docker compose --profile monitoring up -d`.

Processing runs as Celery tasks in `apps/worker/tasks/`; jobs are queued through the API, not run from the command line.

## Project layout

```
apps/api/        FastAPI: uploads, jobs, exports
apps/worker/     Celery tasks (ingest, analyze, assets, render, export) and the pipeline stages
apps/frontend/   Next.js dashboard: job list and job detail
docker/          notes on the Docker services
```

Storage: SQLite for jobs, MinIO (S3-compatible) for audio and rendered video, Redis as the Celery broker.

## V1 checklist

- [ ] Upload MP3 / WAV via browser
- [ ] AI transcription with word-level timestamps
- [ ] Mood, genre and energy detection
- [ ] Generate 3 Shorts (1080×1920 MP4)
- [ ] Generate a lyric video
- [ ] Generate a visualizer video
- [ ] Real-time progress via server-sent events
- [ ] Download exports from the dashboard

## Running cost

| Environment | Cost |
|---|---|
| Local development | $0 |
| Hetzner CX22 VPS | ~€4 / month |
| Cloudflare R2 (10 GB storage) | $0 |
| AI and ML tools | $0 |
