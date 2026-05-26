# VidVault

VidVault is a deploy-ready full-stack video downloader interface built with React, Vite, Tailwind CSS, Node.js, Express, yt-dlp, and FFmpeg.

It lets users paste a public URL from YouTube, Instagram, Facebook, Twitter/X, TikTok, Vimeo, or Dailymotion, fetches metadata and available formats, then prepares MP4 video or MP3 audio downloads. HD video formats use yt-dlp selectors that merge best video with best audio through FFmpeg when the platform exposes separate streams.

## Features

- React + Vite + Tailwind frontend with premium black/red UI
- Dark/light mode, responsive navbar, animated gradient background, glass cards
- Framer Motion transitions, loading states, download progress polling
- Download history in local storage, copy link, QR share, PWA manifest/service worker
- Multi-language labels and clipboard URL detection
- Express API with CORS, Helmet, rate limiting, URL validation, clean errors
- Secure command execution with `spawn` and `shell: false`
- Async download jobs with temporary files and FFmpeg merge support

## Requirements

- Node.js 20+
- npm 10+
- `yt-dlp` installed and available in `PATH`
- `ffmpeg` installed and available in `PATH`

Check tools:

```bash
yt-dlp --version
ffmpeg -version
```

## Installation

```bash
npm install
npm run install:all
cp backend/.env.example backend/.env
cp frontend/.env.example frontend/.env
npm run dev
```

PowerShell equivalents for the copy commands:

```powershell
Copy-Item backend\.env.example backend\.env
Copy-Item frontend\.env.example frontend\.env
```

Frontend: `http://localhost:5173`  
Backend: `http://localhost:4000`

## Environment

Backend `.env`:

```env
PORT=4000
CLIENT_ORIGIN=http://localhost:5173
YTDLP_PATH=yt-dlp
FFMPEG_PATH=ffmpeg
DOWNLOAD_DIR=downloads
MAX_ACTIVE_JOBS=3
JOB_TTL_MINUTES=60
RATE_LIMIT_WINDOW_MS=60000
RATE_LIMIT_MAX=30
```

Frontend `.env`:

```env
VITE_API_URL=http://localhost:4000
```

During local development, Vite also proxies `/api` to the backend.

## API

`POST /api/info`

```json
{
  "url": "https://www.youtube.com/watch?v=..."
}
```

Returns title, thumbnail, duration, uploader, source URL, and normalized formats such as MP4 360p, MP4 720p HD, MP4 1080p Full HD, and MP3 Audio.

`POST /api/download`

```json
{
  "url": "https://www.youtube.com/watch?v=...",
  "type": "video",
  "quality": "1080",
  "title": "Example title"
}
```

Returns a job ID. Poll `GET /api/jobs/:id` until `status` is `ready`, then download from the returned `downloadUrl`.

## Deployment

### Render Backend

1. Create a Render Web Service using the `backend` folder.
2. Build command: `npm install`
3. Start command: `npm start`
4. Add environment variables from `backend/.env.example`.
5. Ensure the instance image has `yt-dlp` and `ffmpeg`. On a Docker deploy, install both in the image.
6. Set `CLIENT_ORIGIN` to the Vercel frontend URL.

### Vercel Frontend

1. Create a Vercel project using the `frontend` folder.
2. Build command: `npm run build`
3. Output directory: `dist`
4. Add `VITE_API_URL=https://your-render-api.example.com`.

### VPS

```bash
git clone <your-repo-url>
cd vidvault
npm run install:all
cp backend/.env.example backend/.env
cp frontend/.env.example frontend/.env
npm run build --prefix frontend
npm start --prefix backend
```

Serve `frontend/dist` with Nginx or Caddy, and proxy `/api` to the backend on port `4000`.

## Legal And Platform Notes

VidVault should only be used for content the user owns, has permission to download, or that is legally downloadable in their jurisdiction. Some platforms block downloads, require login, restrict regions, or change extraction behavior. When that happens, the API returns a clean error message.
