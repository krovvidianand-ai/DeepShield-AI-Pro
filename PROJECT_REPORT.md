# DeepShield AI Pro
## Advanced Multimodal Deepfake Detection and Digital Forensics Platform

### Abstract

DeepShield AI Pro integrates three pretrained neural detectors into a private, CPU-based media inspection application. Images, facial video sequences and speech recordings are processed through distinct ONNX models. A React interface presents raw evidence, limitations, file fingerprints and downloadable forensic reports. The system emphasizes reproducibility and honest uncertainty: model scores are not treated as proven probabilities, and unrelated modality scores are never averaged into a fictitious authenticity percentage. Runtime integration was demonstrated on Windows without a GPU.

### Problem statement

Generative systems make it increasingly difficult to assess media by appearance alone. A useful educational system must combine real inference with traceable file identity and clear interpretation. Constraints include an 8 GB Windows laptop, no paid inference APIs, limited compute, heterogeneous codecs and insufficient domain-specific calibration. A technically credible tool must distinguish model evidence from proof.

### Existing system context

Visual inspection and metadata inspection can provide clues but do not establish whether media was synthesized. Separate research classifiers often require custom preprocessing, GPU environments or manual scripts, and their benchmark results may not transfer to current generators. A polished interface alone does not solve these inference and interpretation problems.

### Proposed system and objectives

The application provides a common upload/job/history/report workflow around dedicated image, sequence and speech detectors. Objectives are genuine local inference, bounded resource use, provenance, uncertainty disclosure, useful visualization and reproducible execution. Scope is an educational single-user workstation; authentication, evidentiary certification and production deployment are outside the completed implementation.

### Technology and requirements

Frontend: React 19, Vite 6, React Router, Tailwind 3 plus custom CSS, Lucide, Recharts 3 and Axios. Backend: CPython 3.12, FastAPI, Uvicorn, Pydantic, Pillow, OpenCV headless, NumPy, ONNX Runtime CPU, SoundFile, SciPy, bundled FFmpeg, SQLite and ReportLab. Tests: Pytest, TestClient, pypdf, Vitest and Testing Library. Full version pins are in the lockfiles.

Hardware target: Windows x64, ordinary CPU, 8 GB RAM, no discrete GPU. Models total approximately 54 MB. Runtime dependencies need more disk space than the weight files; only one heavy inference task is permitted at once.

### Architecture and algorithms

The browser submits multipart media to FastAPI. The server assigns a UUID, calculates SHA-256 while streaming, validates type/size and persists a queued record. A single executor decodes the media, applies exact reviewed model tensor contracts, records raw outputs and releases resources. Browser polling exposes progress while history and health remain available.

Image preparation uses RGB center crops and [0,1] pixel scaling. PE-Core Tiny returns fake/real logits transformed by stable softmax. Since no operating threshold is calibrated for this application, a preferred label accompanies an inconclusive forensic assessment.

Video processing reads sample frames rather than decoding the complete video into memory. Four-second segments supply eight temporally ordered face crops. Haar face/eye detection, eye-roll alignment and stability checks reject unsuitable segments. ImageNet-normalized tensors feed the temporal MTL graph. Sigmoid transforms the three logits; the source's 0.6 deepfake threshold identifies potentially manipulated sequences. Local crop/alignment equivalence is not benchmark-validated, and scores do not identify specific manipulated frames.

Audio decoding enforces duration before allocating the waveform. Channels are averaged, samples are resampled to 16 kHz, and the deterministic first 64,600-sample window is repeat-padded if necessary. AASIST supplies spoof and bona fide logits. Silence is identified before inference. Results remain inconclusive without a validated operating threshold.

Multimodal processing runs visual inference first, releases its session, extracts audio with FFmpeg and runs AASIST. Independent evidence is shown together. Missing audio is explicit. There is no trained fusion mechanism and no synthetic overall probability.

### Model descriptions and dataset references

PE-Core Tiny is the lightweight Perception Encoder-based image detector from Deckard618/imdet, under Apache-2.0. MTL Face Auth is an EfficientNet-B2 temporal multitask detector from shahriarhd/mtl-face-auth, declared MIT in its card. AASIST is the approximately 0.298M-parameter anti-spoofing network based on integrated spectro-temporal graph attention, with an MIT ONNX release from SpeechAntiSpoofingBenchmarks/AASIST.

The sources refer to DeepDetect-25, FaceForensics++, SiW-Mv2 and ASVspoof datasets. Those training/evaluation statements belong to the upstream models. This project has not reproduced their benchmark metrics. Full source links, immutable revisions, checksums, licenses and preprocessing decisions are in MODEL_DECISIONS.md. Public NASA and LibriSpeech-derived fixtures are used only for functional testing, with attribution in TESTING.md.

### Database design and forensic records

Four tables store analyses, model metadata, reports and settings. Each analysis has indexed identity/type/date/status columns plus a complete structured JSON payload. The record contains original basename, hash, bytes, upload time, decoded metadata, model source/revision/checksum, raw outputs, interpreted score labels, processing duration and limitations. Parameterized SQL is used throughout. Search, pagination, date ordering, deletion and report regeneration are implemented.

Default storage keeps analysis records without retaining original personal media. Optional retention is explicit. Metadata and waveform downsampling remain potentially sensitive derived data and are deleted with the analysis. Local storage in a synced directory may be synced by the operating environment independently of inference.

### Implementation and user experience

Eleven functional pages share a responsive dark navy sidebar layout. The dashboard uses database-derived totals and charts. Upload interfaces support drag/drop, browser previews, actual upload/job progress and actionable errors. Model Management runs genuine CPU self-tests and never marks an untested installation ready. Reports are generated from saved completed records, with escaped text, metadata tables, raw outputs, a real sequence-score chart where available, page numbers and the required disclaimer.

### Testing methodology and observed results

Automated testing covers input validation, model tensor contracts, real inference, database/history/report behavior, cleanup and privacy controls, contention, checksum failures and invalid/missing media. Frontend tests cover navigation and API-form behavior; a real browser upload exercises the full Axios-to-FastAPI path. PDFs were parsed and rendered for visual inspection.

Observed integration examples:

| Input | Genuine output | Processing time in one run |
|---|---|---:|
| NASA photograph | Fake score 0.200288; real-image score 0.799712 | 0.538 s |
| Public speech FLAC | Spoof logit -4.365119; bona fide logit 2.712388 | 0.644 s |
| Repeated-photo face MP4 | One valid sequence; deepfake score 0.095246 | 1.379 s |
| Face MP4 with speech | Visual and audio outputs; no fused probability | 5.641 s |

These measurements verify functionality and illustrate outputs. They do not imply accuracy. All examples remain inconclusive under the conservative interpretation policy. The generated video is deliberately a pipeline fixture, not a natural-video benchmark. Updated measurements from reruns can differ.

### Limitations

No representative labeled accuracy evaluation, calibration study, cross-generator testing or confusion matrix is complete. Video face preparation is an approximation of incompletely specified source preparation. Speech detection is limited to the first 4.0375 seconds and does not independently verify speech presence. Native decoder coverage varies. Peak memory was not measured. The single-thread worker lacks hard cancellation for stuck ONNX/OpenCV native calls. The application is unauthenticated and is intended for localhost only. Optional visual explanations are not implemented because no validated model-supported explanation was established.

### Future scope

Evaluate representative labeled media with held-out generators and consented data; publish precision/recall/F1, calibration and failure analysis. Validate video preprocessing against the training pipeline. Add speech activity detection and validated window aggregation, a separately trained fusion model, bounded subprocess workers, cancellation and stronger storage privacy. Larger model experiments may use optional Colab compute without making cloud inference a runtime dependency.

### Conclusion

The project demonstrates real multimodal model execution, evidence persistence, responsive interaction and forensic reporting within a CPU-oriented architecture. Its contribution is a reproducible, transparent integration that exposes uncertainty. Scientific validation of real-world detection performance remains a separate, unfinished research task.
