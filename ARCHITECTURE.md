# System architecture

```text
React browser UI (localhost:5173)
  | Axios /api requests and polling
Vite local proxy
  | localhost:8000
FastAPI validation and job endpoints
  | single heavy-task guard / background thread
  +-- Image decode -> PE-Core Tiny ONNX
  +-- Video decode -> sampled aligned faces -> MTL ONNX
  +-- Audio decode -> mono/resample/window -> AASIST ONNX
  +-- Multimodal -> visual session released -> audio session
  |
SQLite evidence + settings + model metadata
  |
ReportLab PDF from completed persisted records
```

## Source organization

- `frontend/src/layouts/Shell.jsx`: persistent sidebar and connection status.
- `frontend/src/pages/`: dashboard, shared modality upload, history/forensics/reports, model management, settings and about.
- `frontend/src/components/`: evidence views, metadata, charts, errors, report downloads.
- `frontend/src/services/api.js`: Axios URL, transport errors and binary report download.
- `backend/main.py`: application factory, typed endpoints, local origin policy, upload streaming, job orchestration.
- `backend/schemas/`: Pydantic request/record/response models.
- `backend/database/store.py`: parameterized SQLite access; each operation has its own connection/transaction.
- `backend/services/media.py`: signature/decoder checks, image preparation, video limits, audio resampling and FFmpeg extraction.
- `backend/services/pipelines.py`: detector-specific preprocessing, outputs and conservative assessments.
- `backend/models/engine.py`: pinned weight verification, CPU sessions, output contract checks, numerical helpers and provenance.
- `backend/reports/pdf.py`: escaped ReportLab paragraphs, tables, segment chart, interpretation and pagination.
- `scripts/`: Windows setup/start/test, pinned downloads and inference checks.

## Database

SQLite is in `data/deepshield.sqlite3` by default, configurable through `DEEPSHIELD_DATA_DIR`. WAL mode and short transactions reduce contention.

| Table | Key | Data |
|---|---|---|
| analyses | UUID text | indexed filename/type/date/status plus complete typed record JSON |
| model_metadata | modality | last genuine inference timestamp/duration or error |
| forensic_reports | analysis UUID, foreign key | generated PDF path; cascade deletion |
| application_settings | singleton ID | validated limits and retention option |

The JSON record stores SHA-256, bytes, status/stage/progress, metadata, model ID/revision/checksum, raw outputs, scores, assessment, processing time, error, report path. JSON permits distinct evidence shapes for each modality without lossy flattening.

Dashboard statistics derive from completed records; failed jobs do not count as analyzed files. Multimodal uploads have their own distribution category. Daily activity is grouped by stored UTC date; UI timestamps use the viewer's locale. No seeded dashboards or synthetic statistics are created. Integration fixtures use isolated databases; browser smoke tests create genuine test analysis records.

## Job lifecycle and memory

1. Validate modality, extension, installed files and worker availability.
2. Stream upload to a UUID filename, hash it and enforce the per-modality byte limit.
3. Validate signature; create a queued record; submit to the single background executor.
4. Decode and enforce actual dimensions/duration. Run the appropriate pipeline and update stages.
5. Store outputs; optionally retain media if enabled at submission; delete temporary media in `finally`.

Other analysis/model-test requests receive 409 while the worker is occupied. The event loop remains available for health/history polling. ONNX sessions are loaded per modality and released; multimodal models are not resident simultaneously. Video tensors are bounded by duration/frame limits. The application never decodes a whole video into a frame list. Audio is bounded before reading it into memory.

The worker is thread-based, not a hardened subprocess isolation system. FFmpeg has a 45-second subprocess timeout; OpenCV/ONNX calls do not have an independently enforceable kill deadline. A defective native decoder/model may require restarting the backend. Distributed queues, cancellation and crash-resume are not implemented. Interrupted jobs are marked failed on restart and application temporary files are removed. Run exactly one backend process.

## Security and privacy boundary

- Localhost binding, trusted Host values and restricted CORS/origin checks; no cloud inference.
- Multipart request ceiling before spooling; per-file size limits, magic signatures, decoder validation, pixel/frame/channel/sample-rate limits.
- UUID storage filenames, basename-only display filenames, UUID routes, parameterized SQL, escaped report text.
- SHA-256 verified revision-pinned ONNX weights; no pickle loading or remote custom Python model code.
- Safe FFmpeg argument array, restricted file/pipe protocols, timeout and hidden subprocess window.
- No stack traces in frontend responses. Details remain in local server logs.
- No original media retained by default; metadata and derived waveform samples remain in records. Deleting a record removes its report and any retained original.
- No authentication, authorization roles, encryption-at-rest or production multiuser isolation. Local users with filesystem access can read the database. Files in OneDrive may sync independently.

This is an educational local application, not an authenticated network service or legal chain-of-custody certification system. A fingerprint establishes byte identity, not authenticity, authorship or capture history.
