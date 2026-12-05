# RoadGuard AI

Real-time pothole detection, severity assessment, and automated maintenance reporting platform built with **YOLOv11**, **ByteTrack**, **FastAPI**, and **Next.js**.

Designed for sub-second (`<1s`) live video inference on serverless CPU infrastructure with zero idle cost.

[![Live Demo](https://img.shields.io/badge/Live-road--guard--ai--lake.vercel.app-000000?style=flat-square&logo=vercel)](https://road-guard-ai-lake.vercel.app)
[![Backend](https://img.shields.io/badge/API-Azure_Container_Apps-0078D4?style=flat-square&logo=microsoftazure)](https://roadguard-backend.agreeablesky-0ffa5750.centralindia.azurecontainerapps.io/ready)
[![Container](https://img.shields.io/badge/GHCR-roadguard--backend:v2-181717?style=flat-square&logo=github)](https://github.com/tusharsingh-sde/RoadGuardAI/pkgs/container/roadguard-backend)
[![Release](https://img.shields.io/badge/Release-v1.0.0-22c55e?style=flat-square)](https://github.com/tusharsingh-sde/RoadGuardAI/releases)

---

## Screenshots

### 1. Live Detection Dashboard

Real-time YOLOv11 + ByteTrack inference stream displaying severity counters (`Critical`, `High`, `Medium`), live PWD detection logs with estimated dimensions (`W × B × D`), and running repair cost calculation.

![Live Detection Dashboard](./docs/screenshots/roadguard-ai-1.webp)

### 2. Geospatial Mapping & GeoJSON Export

Interactive Leaflet satellite map plotting color-coded, geotagged potholes along the inspected road stretch, paired with one-click PDF access and GeoJSON export controls.

![Geospatial Mapping and GeoJSON Export](./docs/screenshots/roadguard-ai-2.webp)

### 3. Automated Email Dispatch

Instant HTML summary email sent via Gmail SMTP upon session completion, highlighting total potholes, estimated maintenance cost, session ID, cloud PDF link, and the attached report.

![Automated Email Dispatch](./docs/screenshots/roadguard-ai-3.webp)

### 4. Generated Maintenance PDF Report

Multi-page PDF report hosted on Supabase Storage documenting every unique pothole with cropped visual evidence, model confidence, severity tag, physical dimensions, and itemized repair cost.

![Generated Maintenance PDF Report](./docs/screenshots/roadguard-ai-4.webp)

---

## Architecture

```mermaid
flowchart LR
    subgraph Client ["Client Layer"]
        Browser["Next.js Web App (Vercel)"]
        IPCam["IP Webcam / RTSP"]
    end

    subgraph Edge ["Networking & Security"]
        CF["Cloudflare Quick Tunnel (Optional)"]
    end

    subgraph Cloud ["Azure Container Apps (Central India · 2 vCPU / 4 GiB · Scale-to-Zero)"]
        API["FastAPI + WebSockets"]
        Grabber["ZeroBufferFrameGrabber (Daemon Thread)"]
        Worker["Async YOLOv11 + ByteTrack Worker"]
    end

    subgraph Services ["Persistence & Dispatch"]
        Supa["Supabase (Auth · Postgres · Storage)"]
        SMTP["Gmail SMTP (PDF Reports)"]
    end

    Browser <-->|"HTTPS / WSS (JPEG Q55 @ ~15 FPS)"| API
    IPCam -->|"Local LAN"| CF -->|"HTTPS /shot.jpg"| Grabber
    Grabber -->|"Latest Frame Only"| Worker
    Worker -->|"Normalized Boxes + Cost"| API
    API --> Supa
    API --> SMTP
```

---

## Engineering Highlights

### 1. Sub-Second Live Streaming (`<1s` Latency on CPU)

Standard sequential `cv2.VideoCapture.read()` loops suffer from severe MJPEG/FFmpeg buffer bloat when camera input (15–30 FPS) outpaces CPU inference, causing 60s+ lag accumulation. RoadGuard AI resolves this in `/ws/drone-stream` via a decoupled two-thread pipeline:

- **`ZeroBufferFrameGrabber`:** Automatically detects HTTP IP Webcam `/video` URLs and switches to persistent `requests.Session()` keep-alive polling on `/shot.jpg`, bypassing MJPEG stream queues entirely. For RTSP and generic streams, it runs a dedicated daemon reader thread with `OPENCV_FFMPEG_CAPTURE_OPTIONS="fflags;nobuffer|flags;low_delay"` and `CAP_PROP_BUFFERSIZE=1`, continuously draining and discarding stale frames.
- **Decoupled Async Inference:** A background worker pulls only the latest available frame (downscaled to `640px` max width) and runs `YOLOv11 + ByteTrack` at `imgsz=416` behind an `INFERENCE_SEMAPHORE`. Coordinates are normalized for resolution-independent rendering.
- **~15 FPS WebSocket Broadcast:** The main loop streams the freshest live frame with the latest tracked bounding boxes overlaid (JPEG quality `55`), maintaining smooth playback without blocking on model inference.

### 2. Automated Cost Estimation & Reporting

- Full-resolution pothole dimension estimation and severity classification (`Critical`, `High`, `Medium`) with persistent ByteTrack IDs to prevent duplicate counting.
- Captures sharp context crops of unique detections, persists session history to **Supabase**, and dispatches a compiled **PDF maintenance report** via Gmail SMTP upon session completion.

### 3. Production Security & Serverless Cost Control

- **Zero Idle Cost:** Deployed on Azure Container Apps (Consumption profile, `min-replicas: 0`, `max-replicas: 1`) in `centralindia`.
- **SSRF Hardening:** `ALLOW_PRIVATE_CAM_IPS=false` and `ALLOW_LOCAL_CAM=false` block internal network probing in production.
- **Frontend Hardening:** Strict `Content-Security-Policy` (whitelisting exact ACA `https://`/`wss://`, Supabase, and OpenStreetMap origins) and `Permissions-Policy` (`camera=(self), geolocation=(self)`) enforced via `frontend/vercel.json`.

---

## Tech Stack

| Layer | Technology |
| :--- | :--- |
| **Frontend** | Next.js, TypeScript, Tailwind CSS, Leaflet, Vercel |
| **Backend** | FastAPI, Python 3.12, Uvicorn, WebSockets |
| **Computer Vision** | Ultralytics YOLOv11 (`pothole_best.pt`), ByteTrack, OpenCV |
| **Auth & Storage** | Supabase (Google OAuth, Email Auth, PostgreSQL, Storage) |
| **Infrastructure** | Docker, GitHub Container Registry (GHCR), Azure Container Apps |

---

## Connecting an IP Webcam (Cloud Deployment)

Because the backend runs on Azure and blocks private LAN IPs (`192.168.x.x`) for SSRF protection, expose your phone's local stream using **Cloudflare Quick Tunnel** (no account required):

1. Start the **IP Webcam** app on your Android device (same Wi-Fi as your laptop).
   *Recommended video preferences:* `640x480` resolution, `15 FPS`, `~50%` quality.
2. Install `cloudflared` on Windows:
   ```powershell
   winget install --id Cloudflare.cloudflared
   ```
3. Start the tunnel pointing to your phone's local IP:
   ```powershell
   cloudflared tunnel --url http://<PHONE_LOCAL_IP>:8080
   ```
4. Copy the generated `https://<random>.trycloudflare.com` URL, append `/video`, and paste it into RoadGuard AI's **IP/USB Cam** input:
   ```text
   https://<random>.trycloudflare.com/video
   ```
5. Press `Ctrl + C` in the terminal when finished to close the public tunnel.

> **Zero-setup mobile demo:** Open [road-guard-ai-lake.vercel.app](https://road-guard-ai-lake.vercel.app) directly in your phone's browser on mobile data and select **Use Device Camera**.

---

## Local Development & Docker

### 1. Backend (Docker — Recommended)

```bash
# Pull the pre-built production image
docker pull ghcr.io/tusharsingh-sde/roadguard-backend:v2

# Or build locally (venv/ and .env are excluded via .dockerignore)
cd backend
docker build -t roadguard-backend:local .
docker run -p 8000:8000 --env-file .env roadguard-backend:local
```

### 2. Frontend

```bash
cd frontend
npm install
npm run dev
```

---

## Environment Variables

### Backend (`backend/.env`)

| Variable | Description |
| :--- | :--- |
| `SUPABASE_URL` | Supabase project URL |
| `SUPABASE_KEY` | Supabase service/secret key |
| `SUPABASE_BUCKET` | Storage bucket name (e.g., `pothole-reports`) |
| `SENDER_EMAIL` | Gmail address used for automated PDF reports |
| `SENDER_APP_PASSWORD` | 16-character Gmail App Password (no spaces) |
| `ALLOWED_ORIGINS` | Comma-separated CORS origins (no trailing slashes) |
| `REQUIRE_AUTH` | Enforce JWT authentication (`true` in production) |
| `ALLOW_PRIVATE_CAM_IPS` | Block LAN/private IP SSRF (`false` in production) |

### Frontend (`frontend/.env.local`)

| Variable | Description |
| :--- | :--- |
| `NEXT_PUBLIC_SUPABASE_URL` | Supabase project URL |
| `NEXT_PUBLIC_SUPABASE_ANON_KEY` | Supabase publishable anon key |
| `NEXT_PUBLIC_BACKEND_URL` | Live backend base URL (no trailing slash) |

---

## License

This project is open source. See the repository for license details.

---

<p align="center">
  Built by <a href="https://github.com/tusharsingh-sde">Tushar Singh</a>
</p>
