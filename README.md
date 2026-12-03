# DeepShield AI Pro

Advanced Multimodal Deepfake Detection and Digital Forensics Platform. A Windows-friendly, local CPU application for a B.Tech Data Science mini-project.

## What works

- React/Vite dashboard and all eleven requested pages, with responsive dark styling.
- FastAPI asynchronous jobs, one heavy task at a time, progress polling and bounded uploads.
- Genuine ONNX inference: PE-Core Tiny for images, MTL Face Auth for face sequences, AASIST for speech.
- Multimodal video/audio extraction with independent evidence and missing-audio handling.
- SHA-256 fingerprints, SQLite history, search/filter/sort/delete, model self-tests and resource settings.
- Downloadable ReportLab forensic PDFs containing actual saved outputs and limitations.
- Media deleted after processing by default; optional retention is explicit.

No API keys, paid inference services, remote model code execution, fabricated scores, or GPU are required. Public model files total 54.0 MB and are already downloaded in this checkout.

## Start this installed checkout

Open two PowerShell terminals in `DeepShield-AI-Pro`:

```powershell
# Terminal 1
.\scripts\start-backend.ps1
```

```powershell
# Terminal 2
.\scripts\start-frontend.ps1
```

Open <http://127.0.0.1:5173>. API documentation: <http://127.0.0.1:8000/docs>.
If PowerShell blocks script execution, use `powershell -NoProfile -ExecutionPolicy Bypass -File .\scripts\start-backend.ps1` for that invocation; no persistent execution-policy change is needed. The equivalent direct commands are in INSTALLATION.md.

On a fresh checkout run `powershell -NoProfile -ExecutionPolicy Bypass -File .\scripts\setup.ps1`. Installation needs network access; analysis is offline after setup.

## Reading results honestly

Image scores are a two-logit softmax with index 0 = fake and index 1 = real. Audio displays raw spoof and bona fide logits, with higher bona fide logit meaning more bona fide model evidence. Neither source supplies a validated operating threshold for this application. Those modules show a model preference, while the forensic assessment stays **Inconclusive**.

Video applies the published deepfake-head threshold of 0.6 to each valid eight-frame sequence. A threshold crossing yields **Potentially Manipulated**. A low score is not a certificate of authenticity. No valid face sequence yields **Inconclusive**. Multimodal output presents the independent evidence, without averaging unrelated scores.

The application has not been evaluated on a representative labeled deepfake dataset. No accuracy, precision, recall, F1, or calibrated probability is claimed. See MODEL_DECISIONS.md and COMPLETION_REPORT.md.

## Verification

```powershell
.\scripts\test-project.ps1
.\.venv\Scripts\python.exe scripts/verify_models.py
```

Backend integration tests execute real models. Frontend component tests mock transport solely to verify UI behavior; the application never uses mock predictions. The separate uploaded-media smoke test uses downloaded public fixtures and writes reports to `test-results/`.

## Documentation

| Document | Contents |
|---|---|
| INSTALLATION.md | Prerequisites, exact commands, Windows troubleshooting |
| MODEL_SETUP.md | Reproducible downloads and CPU self-tests |
| MODEL_DECISIONS.md | Licenses, revisions, preprocessing, labels, limitations |
| ARCHITECTURE.md | Components, database, jobs and security boundaries |
| API_DOCUMENTATION.md | Routes, response formats and errors |
| TESTING.md | Tests, fixtures and verification boundaries |
| PROJECT_REPORT.md | Academic project report |
| COMPLETION_REPORT.md | Observed results and remaining work |

This checkout resides under OneDrive. The application sends no media to inference services, but OneDrive can independently sync files in its folders. For storage that is strictly local to the device, run the project from a non-synced directory or set `DEEPSHIELD_DATA_DIR` to a non-synced directory before starting the backend.
