# Windows installation and execution

## Prerequisites

- Windows x64, 8 GB RAM, CPU only; no CUDA.
- Python 3.11 or 3.12. This machine originally had Python 3.14.2; a project-local CPython 3.12.16 runtime was installed under `.runtime/python/` and `.venv/` was created using the standard `venv` module.
- Node.js 20 or newer (tested: 20.18.0) and npm (tested: 10.8.2).
- Internet access for the first dependency/model installation. No internet needed for inference.
- Allow roughly 1.5 GB free space for the runtime, dependencies, caches, fixtures and builds. Uploaded media and long histories require extra space.

Check prerequisites:

```powershell
python --version
node --version
npm --version
```

Download missing prerequisites from https://www.python.org/downloads/windows/ and https://nodejs.org/. No global FFmpeg installation is required: `imageio-ffmpeg` supplies a Windows executable. OpenCV and SoundFile decoding must support the actual uploaded codec; a listed extension alone is insufficient.

## Automated setup

```powershell
Set-Location 'C:\Users\ANANDH\OneDrive\Documents\AVS JOB\DeepShield-AI-Pro'
powershell -NoProfile -ExecutionPolicy Bypass -File .\scripts\setup.ps1
```

If the system Python is not 3.11/3.12, setup downloads a project-local 3.12 using `uv`, then uses its standard-library `venv` launcher. This avoids an Application Control problem encountered with the initial uv-generated environment launcher. Setup does not turn off Windows protections.

## Manual setup with Python 3.12 on PATH

```powershell
python -m venv .venv
.\.venv\Scripts\python.exe -m pip install -r backend/requirements-lock.txt
Push-Location frontend
npm ci
Pop-Location
.\.venv\Scripts\python.exe scripts/download_models.py
```

`requirements-lock.txt` and `frontend/package-lock.json` pin the tested environment. `backend/requirements.txt` describes the compatible direct dependency ranges. PyTorch and Librosa were deliberately omitted: all three chosen models execute in ONNX Runtime; SciPy supplies deterministic resampling, avoiding heavier unused dependencies.

## Launch

From the project directory, terminal 1:

```powershell
.\.venv\Scripts\python.exe -m uvicorn backend.main:app --host 127.0.0.1 --port 8000 --workers 1
```

Terminal 2:

```powershell
Set-Location frontend
npm run dev
```

Or run the two `scripts/start-*.ps1` files. Open http://127.0.0.1:5173. Keep both terminals open. Ctrl+C stops a server. Do not run multiple backend workers: the single-worker memory guard is process-local.

## Tests and production frontend build

```powershell
.\.venv\Scripts\python.exe -m pytest -q
.\.venv\Scripts\python.exe scripts/verify_models.py
Push-Location frontend
npm test
npm run build
npm audit
Pop-Location
```

The frontend build output is `frontend/dist/`. Vite development provides the `/api` proxy. To host the built frontend separately, configure a reverse proxy for `/api` or set `VITE_API_BASE_URL` and explicitly allow that local origin in the backend. No hosted deployment is included.

## Configuration

```powershell
# Optional, before launching the backend:
$env:DEEPSHIELD_THREADS = '2'
$env:DEEPSHIELD_DATA_DIR = 'C:\path\to\non-synced\deepshield-data'
# Optional alternative directory with the same image/video/audio layout:
$env:DEEPSHIELD_MODEL_DIR = 'C:\path\to\model_weights'
```

The Settings page saves upload/duration limits and retention in SQLite. Default limits: image 10 MB; video 80 MB / 30 s; audio 20 MB / 60 s. Hard ceilings protect laptop resources. Images are limited to 20 megapixels and videos to 4K/18,000 frames.

## Troubleshooting

- If port 8000/5173 is already in use, stop the existing server before launching another. Vite uses `strictPort` so it cannot silently change the API origin.
- In the Codex sandbox, Windows asyncio's loopback socket pair stalled. Run tests/server with the tool's approved network permissions. Normal local PowerShell does not have that sandbox restriction.
- `Not Tested` means weights are installed but this server has not verified inference yet. Use Model Management's CPU self-test; `Ready` is assigned only after a valid model output.
- A 503 means a model is unavailable; rerun the checksum-verified downloader. A 409 means the one CPU worker is occupied. Invalid codec/duration errors appear in job history.
- The project uses a local Python runtime: moving the folder can invalidate `.venv` paths. Recreate the environment with `setup.ps1` after relocating, using a fresh `.venv` directory.
- Do not expose this educational unauthenticated API to the internet.
