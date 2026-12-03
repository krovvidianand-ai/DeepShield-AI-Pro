# Testing and evidence

## Commands

```powershell
.\scripts\test-project.ps1
.\.venv\Scripts\python.exe scripts/verify_models.py
.\.venv\Scripts\python.exe scripts/integration_smoke.py
```

The last command needs the documented fixtures under `test-results/fixtures/`. Unit/API tests generate their own image, WAV and faceless MP4. Model tests require the real downloaded ONNX weights and fail clearly if missing; they are not silently skipped or replaced with predictors.

## Test layers

Backend Pytest/FastAPI TestClient checks:

- Health, settings validation, origin/host restrictions.
- Extension/signature/empty/oversized/corrupted files and missing weights.
- RGB resize/crop/range, repeat padding, stereo conversion and resampling.
- Genuine CPU inference with all three weight files and Ready-state transition.
- Image submission, true SHA-256, SQLite counts/search/history, PDF contents, deletion.
- Media retention opt-in and cleanup.
- Video without faces, video without audio, duration limit.
- Actual waveform inference and silence handling.
- Worker contention, active-job deletion/report rejection, checksum refusal.

Frontend Vitest/Testing Library checks all eleven routes, sidebar navigation, client validation, disabled upload controls and FormData/error integration. Transport is mocked only inside this test file; runtime UI exclusively uses backend responses.

Vite production build verifies module compilation and emits split React/chart bundles. npm audit was checked after upgrading Recharts to v3 and Vitest to a patched v4 release.

## Public fixtures and integration run

1. NASA Eileen Collins photograph, 512x512, via scikit-image v0.19.3: https://raw.githubusercontent.com/scikit-image/scikit-image/v0.19.3/skimage/data/astronaut.png . Public-domain provenance: https://scikit-image.org/docs/stable/api/skimage.data.html#skimage.data.astronaut . SHA-256 `88431cd9653ccd539741b555fb0a46b61558b301d4110412b5bc28b5e3ea6cb5`.
2. `Narsil/asr_dummy/1.flac`: https://huggingface.co/datasets/Narsil/asr_dummy/resolve/main/1.flac . Its reviewed loader identifies LibriSpeech as the source: https://huggingface.co/datasets/Narsil/asr_dummy/blob/main/asr_dummy.py . LibriSpeech is CC BY 4.0: https://www.openslr.org/12/ . The loader is inspected as text and never executed.
3. Generated four-second, 8-fps face video from a cropped/resized repetition of that photograph. This deliberately controlled fixture verifies face detection/alignment/sequence inference, not natural motion or detection accuracy.
4. The face fixture muxed with the first four seconds of speech using FFmpeg. This exercises both modalities and extraction.

`integration_smoke.py` sends all four through the real multipart API in an isolated database, asserts successful model outputs, checks history/statistics and generates four PDFs. Results and raw logits are in `test-results/integration-results.json`. Test media are clearly separate from personal uploads.

Browser QA verified a real image selection/upload/result through Axios, genuine persisted dashboard counts, model-management CPU tests, and desktop/mobile layouts (1440px/390px). The screenshot is `test-results/dashboard.jpg`. The browser smoke-test records remain available in the local history; they are actual processed public test files.

## PDF verification

Report content is checked with pypdf against the saved filename, hash, model and required disclaimer. Image and multimodal reports were rendered with Poppler to PNG and visually inspected for tables, wrapping, headers, footers and charts. These checks validate presentation/content, not forensic accuracy.

## What is not measured

No representative labeled benchmark or confusion matrix has been run. No accuracy/precision/recall/F1 claim is supported. Self-tests on zeros and generated fixtures verify numerical execution only. Natural facial videos, diverse manipulated clips, a broad range of codecs, accents, languages and modern speech generators remain evaluation work. Peak RAM has not been instrumented. Reported timings are single local measurements, not performance guarantees.

In the Codex network sandbox, Windows asyncio loopback initialization hangs; tests were rerun with approved local networking permissions. The current FastAPI/Starlette TestClient emits an httpx deprecation warning; tests pass with the pinned httpx version.
