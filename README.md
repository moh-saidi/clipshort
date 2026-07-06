# Viral Shorts Clipper
<img width="1644" height="925" alt="image" src="https://github.com/user-attachments/assets/33eaa500-ee7c-4876-9733-eb0f7d41569c" />



Paste a YouTube link and get viral-ready 9:16 clips with burned subtitles. No GPU needed — uses YouTube captions by default, Whisper only runs as fallback.

## Demo

Open the notebook in Google Colab, run all cells, and you get a public URL (via ngrok) with a dark-themed web UI. Paste any YouTube URL, configure clip count/duration, and watch clips appear one by one as they're generated.

## How It Works

```
YouTube URL
    │
    ▼
1. Download video (yt-dlp)
2. Get transcript (YouTube captions ▶ Whisper fallback)
3. Split into candidate segments (20-90s)
4. Score by audio energy (loudness, peaks, variance) + text heuristics (hooks, questions, numbers)
5. LLM (Gemini) ranks the top shortlist with titles & reasons
6. For each winning clip:
    ├─ Cut segment from source
    ├─ Vertical reframe to 9:16 (face-tracking via MediaPipe / OpenCV Haar)
    ├─ Generate SRT subtitles (word-accurate, chunked for readability)
    ├─ Burn subtitles onto video
    └─ Generate thumbnail
```

### Scoring Pipeline

| Stage | Method | Speed |
|-------|--------|-------|
| Audio energy | RMS envelope analysis on 16kHz PCM | ms |
| Text heuristics | Hook patterns, punctuation, numbers, personal markers | ms |
| Final ranking | Gemini LLM on shortlist (top 15-25 candidates) | ~30s |

## Features

- **Web UI** — dark mode, skeleton loading, real-time polling, in-browser video player
- **Real-time streaming** — clips appear in the grid the moment each one finishes processing
- **Face-aware reframing** — detects speaker position and centers the crop on the face
- **Burned subtitles** — word-accurate SRT with bold white text, black outline, bottom-center
- **YouTube captions first** — no GPU needed for most videos; Whisper (tiny model) auto-falls back
- **ngrok tunnel** — share your instance publicly without deployment

## Requirements

- Python 3.10+
- ffmpeg
- A [Gemini API key](https://aistudio.google.com/apikey) (free tier works)

## Setup

### Option A: Google Colab (recommended)

1. Open the notebook in Colab
2. Set your `GEMINI_API_KEY` in Cell 2 (Config)
3. (Optional) Set `NGROK_AUTH_TOKEN` for a custom subdomain
4. Run all cells
5. Click the ngrok URL printed at the bottom

### Option B: Local

```bash
pip install yt-dlp openai-whisper flask flask-cors pyngrok mediapipe opencv-python-headless requests
```

Edit the config section and run:

```bash
python notebook.ipynb  # or convert to .py first
```

## Configuration

Edit **Cell 2** (only cell you need to touch):

| Variable | Default | Description |
|----------|---------|-------------|
| `GEMINI_API_KEY` | — | Your Gemini API key (required) |
| `GEMINI_MODEL` | `gemini-flash-latest` | Model for ranking |
| `NGROK_AUTH_TOKEN` | — | Ngrok auth (optional, for custom subdomain) |
| `MIN_CLIP_DURATION` | 30 | Minimum clip length in seconds |
| `MAX_CLIP_DURATION` | 90 | Maximum clip length in seconds |
| `TOP_N_CLIPS` | 5 | Number of clips to produce |
| `WHISPER_MODEL` | `tiny` | Whisper model size (tiny/base/small/medium/large) |
| `OUTPUT_DIR` | `/content/clipper/outputs` | Output directory |

## UI Controls

| Control | Options |
|---------|---------|
| How many clips? | 3, 5, 8, 10 |
| Clip length | ~30s, ~60s |
| Transcript source | Auto (YT first), YT captions, Whisper |

## Project Structure

```
Viral Shorts Clipper
├── Cell 1 — Install dependencies (ffmpeg, yt-dlp, whisper, flask, mediapipe, opencv)
├── Cell 2 — Config (API keys, duration, clip count)
├── Cell 3 — Pipeline functions
│   ├── ask_llm()              Gemini API wrapper with retries
│   ├── get_video_info()       YouTube metadata (title, thumbnail, duration)
│   ├── download_video()       yt-dlp with best-quality MP4
│   ├── get_yt_captions()      YouTube JSON3 subtitle parser
│   ├── transcribe_whisper()   Whisper fallback transcription
│   ├── build_segments()       Sliding-window segment builder
│   ├── extract_audio_wav()    FFmpeg audio extraction for analysis
│   ├── compute_energy_profile()   RMS energy envelope (1s windows)
│   ├── score_segment_audio()      Energy-based scoring (loudness, peaks, variance)
│   ├── score_segment_text()       Lexical hook detection
│   ├── heuristic_score_candidates()   Composite audio + text ranking
│   ├── score_segments()            LLM shortlist ranking / fallback to heuristics
│   ├── cut_clip()                  Lossless-ish clip extraction (libx264 CRF 18)
│   ├── vertical_reframe()          Face-tracking 9:16 crop
│   ├── generate_srt()              Word-chunked SRT generation (4 words/chunk)
│   ├── burn_subtitles()            Burn SRT via FFmpeg subtitles filter
│   └── run_pipeline()              Orchestrator with progress callbacks
├── Cell 4 — Flask web UI (HTML/CSS/JS + REST API)
└── Cell 5 — Launch (Flask + ngrok tunnel)
```

## API Endpoints

| Route | Method | Description |
|-------|--------|-------------|
| `/` | GET | Web UI |
| `/start` | POST | Start a clipping job |
| `/status/<job_id>` | GET | Poll job progress & clips |
| `/thumbnail/<job_id>/<filename>` | GET | Clip thumbnail JPEG |
| `/video/<job_id>/<filename>` | GET | Stream clip (range requests) |
| `/download/<job_id>/<filename>` | GET | Download clip |

## Example Run

Tested on a ~12min podcast (297MB, YouTube ID `32u5T6lO8qk`):

- Download: ~5s (bursty Colab bandwidth)
- Whisper transcription: ~3min (tiny model)
- Audio analysis + heuristics: ~2s
- LLM ranking: ~30s
- Clip rendering (4 clips): ~17min (bottlenecked by vertical reframe + subtitle burn)
- **Total: ~20min**

## Known Limitations

- Vertical reframe runs per-clip sequentially and is slow (ffmpeg re-encode per step)
- Face detection only samples every 10th frame — ok for a talking head, not for rapid motion
- Whisper fallback requires downloading the full audio; YT captions are near-instant
- In-browser video player serves via Flask (no CDN) — fine for local/Colab, not for production
- Jobs stored in-memory (`jobs = {}`) — lost on server restart

## License

MIT
