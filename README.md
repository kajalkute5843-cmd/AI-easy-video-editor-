# AI Video Studio — Web App & Backend Integration

Mobile- and desktop-friendly AI video editor supporting **Upload → Edit → Generate → Preview → Download**, Reference-Inspired style analysis (non-copying), and **Auto Montage** with editable scene order, beat cuts, camera movement, and captions.

## Features
- **Upload**: Reference video (`MP4, MOV, WebM`, max 100 MB) and multiple photos/video clips (`JPG, PNG, WebP, MP4, MOV, WebM`, max 50 MB/file, up to 20 files) with progress bar, cancel button, file validation errors, reordering (`↑`/`↓`), and remove buttons.
- **Edit**: Choose between **Reference-Inspired AI** (style/pacing/camera/text/music mood without copying reference media, logos, watermarks, or audio) and **Auto Montage** (editable scene order, beat cut duration, camera motion, and suggested captions). Supports **9:16**, **16:9**, **1:1**, duration, text placement, transitions, music mood, and subtitles.
- **Generate & Preview**: Live multi-stage progress indicator with cancel, Play/Pause, **Start se dekhein**, timeline scrubber, and **Settings badal kar dobara generate karein**.
- **Honest Demo Mode**: When no live AI/FFmpeg backend is connected, the UI clearly states **“Demo mode—abhi asli video generate nahi hota”** and never fakes an MP4 download.

## Connecting a Backend Service
1. Start the included backend scaffold (requires Node.js):
   ```sh
   node server/server.js
   ```
2. Open `index.html` in your browser, click **Backend API**, enter `http://localhost:3001`, and click **Test & Connect**.
3. To render real MP4s, implement your FFmpeg + AI vision/beat pipeline inside `POST /api/jobs` in `server/server.js` and return `mp4Url: "/api/jobs/<id>/download"`.

*made by kajal*
