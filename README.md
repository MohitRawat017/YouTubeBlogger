# YouTube to Blog Pipeline

Fetch YouTube transcripts, fall back to yt-dlp plus Whisper when captions are not
available, turn transcripts into Markdown blog posts, and publish Blogger drafts.
The pipeline can run from the CLI or through the local web app.

Run every script from the repo root. Scripts resolve `config.yaml`, `.env`,
`client_secret.json`, and `token.json` relative to the root.

## Structure

```text
backend/              FastAPI app, job store, orchestration
frontend/             React/Vite control room UI
transcription/        transcript API plus yt-dlp/Whisper fallback
blog/                 blog generation and Blogger publishing
tests/                unit tests for backend, blog, publish, yt-dlp helpers
config.yaml           Whisper and LLM defaults
requirements.txt      transcription/blog dependencies
requirements-web.txt  FastAPI web dependencies
workspaces/           resumable channel outputs, ignored by git
data/                 SQLite job database, ignored by git
cookies/              optional YouTube cookies, ignored by git
```

## Local Web App

```bash
git clone https://github.com/MohitRawat017/YouTubeBlogger.git
cd YouTubeBlogger
pip install -r requirements-web.txt
cd frontend
npm install
npm run build
cd ..
python -m uvicorn backend.main:app --host 127.0.0.1 --port 8000
```

Open `http://127.0.0.1:8000`, connect Blogger locally if needed, paste a channel
URL, and choose a required start/end range. Repeated channel runs resume from the
same workspace and skip already-published Blogger drafts through `published.json`.

## CheapCUDA GPU Deployment

The production Docker path runs the full web app plus Whisper fallback in one GPU
container. It installs `ffmpeg`, Deno, and `yt-dlp[default]` for current YouTube
EJS challenge support. The compose file binds to localhost only; reach it with an
SSH tunnel instead of exposing the app publicly.

```bash
docker compose build
docker compose up -d
ssh -L 8000:127.0.0.1:8000 user@server
```

Prepare these files/directories on the server before `docker compose up`:

```text
.env                  LLM/Blogger config; use .env.example as the template
token.json            Blogger OAuth token generated locally, writable for refresh
client_secret.json    Blogger OAuth client secret
workspaces/           persistent channel outputs
data/                 persistent FastAPI job database
cookies/              optional cookies/cookies.txt for yt-dlp retry only
```

In production, keep `DISABLE_BROWSER_OAUTH=1`. Generate or reconnect Blogger
OAuth locally, upload `token.json`, then use Check token in the UI.

## CLI Pipeline

```bash
# API captions first, Whisper fallback for videos without captions
python transcription/transcribe.py https://www.youtube.com/@channel/videos --start 1 --end 20

# Generate Markdown posts from transcripts
python blog/blogify.py Channel_Name

# Publish Blogger drafts
python blog/publish.py Channel_Name --draft
```

## Configuration

```yaml
model: "Systran/faster-distil-whisper-large-v3"
device: "cuda"
compute_type: "float16"
return_timestamps: true
keep_audio: false
save_local: true
send_telegram: false

llm:
  base_url: "https://api.groq.com/openai/v1"
  api_key_env: "GROQ_API_KEY"
  model: "llama-3.3-70b-versatile"
  temperature: 0.7
```

Useful deployment env vars (see `.env.example`):

```text
GROQ_API_KEY=              # or LLM_API_KEY; the LLM client reads LLM_API_KEY first
BLOGGER_BLOG_ID=
DISABLE_BROWSER_OAUTH=1
YTDLP_USE_COOKIES=auto     # auto | always | never — see transcription/youtube_access.py
YTDLP_COOKIE_PATH=/app/cookies/cookies.txt
YTDLP_USER_AGENT=Mozilla/5.0 ...
YTDLP_SLEEP_MIN=3
YTDLP_SLEEP_MAX=6
# Optional: only when send_telegram is true in config.yaml
TELEGRAM_BOT_TOKEN=
TELEGRAM_CHANNEL_ID=
```

Blogger publishing also needs `client_secret.json` and a writable `token.json`
in the repo root (both are git-ignored). In production keep
`DISABLE_BROWSER_OAUTH=1`, generate/reconnect Blogger OAuth locally, upload
`token.json`, then use **Check token** in the UI.

## Verification

Install the web/transcription dependencies first (the test suite imports
`yt_dlp`, `fastapi`, `openai`, and the Google client libraries):

```bash
pip install -r requirements-web.txt
python -m unittest discover -s tests
cd frontend && npm ci && npm run build
python transcription/transcribe.py --help
```

## Limitations

- **YouTube access can break or need cookies:** caption/audio fetching uses
  `youtube-transcript-api` and `yt-dlp`; updates to YouTube may require updating
  `yt-dlp`, supplying cookies, or using the Docker image's Deno/JS runtime.
- **Whisper fallback is heavy:** the default model is
  `Systran/faster-distil-whisper-large-v3` on CUDA. Without a GPU, switch
  `config.yaml` to `device: cpu` and `compute_type: int8`; expect slow
  transcription.
- **Blogger OAuth setup is manual:** you must create a Google Cloud OAuth client,
  place `client_secret.json` in the repo root, and generate `token.json` locally.
- **Local single-user app:** jobs and job state live in a local SQLite database
  and a single FastAPI process; there is no user authentication.
- **Tests mock external services:** the unit tests do not call YouTube, Groq, or
  Blogger; live runs need real credentials and network access.
- **No license file** is present in this repository.

### First CheapCUDA smoke test:

1. Run a range `1-1` where YouTube transcript API succeeds; expect `youtube-api`.
2. Run a range `1-1` that requires audio fallback; expect `yt-dlp:no-cookies` or
   `yt-dlp:cookies`.
3. Rerun the same range; expect workspace resume and Blogger ledger skip.
