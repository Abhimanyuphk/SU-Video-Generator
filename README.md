# SU Video Generator

**AI-Powered Video-to-Shorts Generator** — Turn long YouTube videos or local video uploads into ready-to-share vertical 9:16 Shorts, Reels, and TikToks using **Google Gemini**, **faster-whisper**, **Active Speaker Tracking**, and **FFmpeg**.

**Developed & Maintained by Abhimanyu Kumar** ([GitHub](https://github.com/Abhimanyuphk))

---

## 1. Project Introduction

**SU Video Generator** is a customized, self-hostable AI video-to-Shorts platform built on top of the open-source [OpenShorts](https://github.com/mutonby/openshorts) architecture. It automates the hardest parts of short-form video creation: transcribing speech with word-level timestamps, identifying high-engagement moments with Google Gemini, tracking active speakers in 9:16 vertical framing, burning synchronized captions, and exporting polished clips.

## 2. About SU Video Generator

- **Single External AI Provider**: Uses **Google Gemini** (`GEMINI_API_KEY`) as the sole external AI API for content analysis, meaningful moment detection, clip selection, hook overlays, titles, and descriptions.
- **No Social-Publishing Bloat**: Focused purely on high-quality video-to-Shorts generation, preview, editing, and export without third-party social publishing dependencies.
- **Multilingual Captioning**: Built-in ON/OFF caption toggle (enabled by default) with support for **Auto Detect**, **English**, **Hindi**, and **Hinglish**.

## 3. Developer Information

- **Project Name**: SU Video Generator
- **Developer**: Abhimanyu Kumar
- **Maintainer**: Abhimanyu Kumar
- **GitHub**: [https://github.com/Abhimanyuphk](https://github.com/Abhimanyuphk)
- **Category**: AI-Powered Video-to-Shorts Generator

## 4. Features

- **YouTube URL & Local Video Upload**: Paste a YouTube link or upload MP4/MOV files directly.
- **Gemini AI Moment Detection**: Two-pass scoring and selection of meaningful moments with virality scores, titles, and descriptions.
- **Active Speaker Tracking & Smart 9:16 Reframing**: MediaPipe + YOLOv8 face-aware tracking, split-speaker layouts, screencast layouts, and blurred-background framing.
- **Captions System**:
  - Captions ON/OFF toggle (ON by default).
  - Language selection: **Auto Detect**, **English**, **Hindi**, and **Hinglish**.
  - Word-level synchronized ASS/SRT subtitles burned cleanly into exported videos (or omitted when OFF).
- **Interactive Clip Editor**: Word-level cuts, segment adjustments, framing overrides, hook overlays, and fast re-renders.
- **YouTube Studio**: AI-generated titles, thumbnails, and descriptions.
- **Video Preview & Download**: Stream generated clips in the browser and download individual clips or a ZIP archive.

## 5. Technologies Used

| Layer | Technologies |
|---|---|
| **Backend** | Python 3.11+, FastAPI, Uvicorn, Pydantic, `google-genai`, `python-dotenv` |
| **Transcription** | `faster-whisper` (and optional NVIDIA Parakeet on GPU) |
| **Video & Vision** | FFmpeg, OpenCV, MediaPipe, Ultralytics YOLOv8, PySceneDetect, `yt-dlp` |
| **Frontend** | React 18, Vite 4, Tailwind CSS 3.4, Remotion Player, Lucide Icons |
| **Infrastructure** | Docker, Docker Compose |

## 6. System Requirements

- **OS**: Windows (WSL2 / Docker Desktop), macOS, or Linux
- **RAM**: 8 GB+ recommended
- **Python**: 3.11 or 3.12 (for local backend execution)
- **Node.js**: 18+ / 20+ (for frontend build/dev)
- **FFmpeg**: Required in `PATH` (included automatically in Docker)
- **GPU (Optional)**: NVIDIA CUDA GPU with NVENC for hardware-accelerated rendering

## 7. Installation Instructions

```bash
# 1. Clone the repository
git clone https://github.com/Abhimanyuphk/su-video-generator.git
cd "SU Video Generator"

# 2. Backend dependencies
pip install -r requirements.txt

# 3. Frontend dependencies
cd dashboard
npm install
cd ..
```

## 8. Gemini API Configuration

1. Obtain a Gemini API key from [Google AI Studio](https://aistudio.google.com/app/apikey).
2. Add it to your local `.env` file (never commit `.env` to GitHub):

```env
GEMINI_API_KEY=your_gemini_api_key_here
```

Alternatively, you can enter your Gemini API key in the dashboard **Settings** tab (stored locally in your browser).

## 9. Environment Setup

Copy `.env.example` to `.env` and configure your environment variables:

```bash
cp .env.example .env
```

Key variables:
- `GEMINI_API_KEY` — Required for Google Gemini AI analysis, moment detection, and title/description generation.
- `GEMINI_MODEL` — Optional override (defaults to `gemini-3.1-flash-lite`).
- `WHISPER_MODEL` — Transcription model size (default `small`).
- `FFMPEG_ENCODER` — `x264` (default), `nvenc`, or `auto`.
- `MAX_CONCURRENT_JOBS` — Concurrent processing limit.

## 10. Running the Application

**Backend (FastAPI):**
```bash
uvicorn app:app --host 0.0.0.0 --port 8000
```

**Frontend (Vite Dev Server):**
```bash
cd dashboard
npm run dev
```

Open `http://localhost:5173` (or `http://localhost:5175` via Docker).

## 11. Docker Setup

```bash
docker compose up --build
```

Services defined in `docker-compose.yml`:
- `backend` (`:8000`) — FastAPI server and video processing pipeline
- `frontend` (`:5175`) — React/Vite dashboard
- `renderer` (`:3100`) — Remotion render service

## 12. Project Structure

```text
SU Video Generator/
├── app.py                  # FastAPI server, API routes, job queue
├── main.py                 # Core video processing, ASR, Gemini analysis, reframing, rendering
├── gemini_worker.py        # Gemini prompts, schemas, cost & error classification
├── transcribe_backends.py  # faster-whisper / Parakeet transcription & language handling
├── subtitles.py            # Word-level SRT/ASS subtitle generation & FFmpeg burning
├── reframe_v2.py           # Active Speaker Tracking & 9:16 face-aware reframing
├── hooks.py                # Hook overlay rendering
├── editor.py               # FFmpeg video effects
├── mcp_server.py           # MCP HTTP endpoint
├── dashboard/              # React + Vite + Tailwind frontend
│   ├── index.html
│   └── src/
│       ├── App.jsx
│       ├── contexts/AuthContext.jsx
│       └── components/
├── docker-compose.yml
├── Dockerfile
├── .env.example
├── LICENSE                 # Upstream MIT License
└── NOTICE                  # Upstream copyright & license notice
```

## 13. Screenshots

Screenshots and demo assets are located under `dashboard/public/screens/` (such as `app-clipcard.webp` and `app-editor.webp`).

## 14. Future Improvements

- Additional regional language presets and custom subtitle font packs
- Batch URL queue processing from the dashboard
- Automated end-to-end integration test suite with sample media fixtures

## 15. License and Third-Party Attribution

- **Upstream Attribution**: SU Video Generator is customized from [OpenShorts](https://github.com/mutonby/openshorts).
- **Core License**: Licensed under the MIT License — see [LICENSE](LICENSE) and [NOTICE](NOTICE) for full copyright and license terms.
- **Cloud Directory**: Files under `cloud/` remain subject to `cloud/LICENSE` per the upstream `NOTICE`.
