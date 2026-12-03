# API reference

Base URL: `http://127.0.0.1:8000`. Interactive OpenAPI schema: `/docs`. All media analysis is local. No API key is required.

| Method | Endpoint | Purpose |
|---|---|---|
| GET | /api/health | CPU engine, worker occupancy, SQLite/retention status |
| GET | /api/dashboard/stats | Completed counts, distribution, outcomes, activity, durations, recent records |
| GET | /api/models/status | Model identity, source, license, size, current status, last inference |
| POST | /api/models/{image,video,audio}/test | Genuine CPU tensor inference and timing |
| POST | /api/analyze/image | Upload JPG/JPEG/PNG/WEBP |
| POST | /api/analyze/video | Upload supported MP4/MOV/WEBM |
| POST | /api/analyze/audio | Upload supported WAV/MP3/FLAC |
| POST | /api/analyze/multimodal | Upload video for independent visual/audio analysis |
| GET | /api/jobs/{id} | Poll persisted stage/progress/result |
| GET | /api/history | Search/filter/sort/paginate records |
| GET | /api/history/{id} | Fetch a full record |
| DELETE | /api/history/{id} | Delete inactive record/report/retained file |
| GET | /api/reports/{id} | Generate/cache/download PDF for a completed record |
| GET | /api/settings | Read limits and retention |
| PUT | /api/settings | Validate and save complete settings object |

## Upload and poll

Send `multipart/form-data` with one field named `file`. The extension and actual file signature must match the requested media family. A successful submission returns HTTP 202:

```json
{"id":"<generated UUID>","status":"queued"}
```

Poll `/api/jobs/<UUID>`. Status is `queued`, `processing`, `completed`, or `failed`. Progress represents completed pipeline stages, not an estimated remaining time. Decoding or inference failures occur asynchronously and appear as a failed job with a readable `error`. A completed job contains `metadata`, `results`, `assessment`, and measured `processing_seconds`.

Result structures:

- Image/audio: model provenance, preprocessing, `scores`, `raw_outputs`, model preference and limitations.
- Video: provenance, sequence `segments` with start/end, coverage status, deepfake/spoof/temporal scores and raw logits. `null` score means the sequence was not analyzed.
- Multimodal: `visual`, `audio`, `summary`, `agreement`, limitations. No fused probability field exists.

## History parameters

`search` (filename substring, max 180 characters), `media_type` (`image`, `video`, `audio`, `multimodal`, or empty), `order` (`asc`/`desc`), `limit` (1-100, default 50), `offset` (nonnegative). Returns `{items: [...], total: n}`. All timestamps are ISO-8601 UTC.

## Settings body

```json
{"image_mb":10,"video_mb":80,"audio_mb":20,"video_seconds":30,"audio_seconds":60,"retain_media":false}
```

Hard maxima: 20/150/40 MB respectively, video 60 seconds, audio 120 seconds. Minimum for each numeric setting is 1. Changes affect future jobs; existing retained media is removed by deleting its analysis, not by changing the switch.

## Error semantics

| Status | Meaning |
|---|---|
| 400 | Untrusted Host header or malformed transport |
| 403 | Untrusted mutation Origin |
| 404 | Record does not exist |
| 409 | CPU worker busy, active record deletion, or report not yet available |
| 413 | File/request exceeds limits |
| 415 | Unsupported extension or mismatching signature |
| 422 | Invalid parameters, invalid UUID, empty upload or settings validation |
| 503 | Missing or failed model during submission/self-test |

The desktop frontend uses Axios, the Vite proxy, upload progress and job polling. Original file previews use browser object URLs and do not need a media-download endpoint. Reports contain saved outputs even after originals are deleted.
