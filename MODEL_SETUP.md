# Model setup

All selected files are small public ONNX graphs with embedded weights. No downloaded Python code is imported or executed. Review snapshots are in `docs/sources/`; those files are evidence, not runtime dependencies.

```powershell
.\.venv\Scripts\python.exe scripts/download_models.py
# Or one model:
.\.venv\Scripts\python.exe scripts/download_models.py --model image
.\.venv\Scripts\python.exe scripts/verify_models.py
```

The downloader uses the immutable revisions and expected sizes/hashes in `model_weights/manifest.json`. It downloads to a `.part` file, enforces the pinned byte count, computes SHA-256, then atomically replaces the model file. Existing valid files are reused. Files with mismatching checksums are refused by inference as well.

| Detector | Local path | Bytes | License |
|---|---|---:|---|
| PE-Core Tiny | model_weights/image/model.onnx | 12,509,961 | Apache-2.0 |
| MTL Face Auth | model_weights/video/model.onnx | 39,873,422 | MIT declared in model card |
| AASIST | model_weights/audio/model.onnx | 1,615,195 | MIT |

Total: 53,998,578 bytes. These weights are installed and executed successfully on this Windows CPU. They are ignored by Git; a fresh checkout must rerun the downloader.

Runtime uses only `CPUExecutionProvider`, at most four configured inference threads (default two), one inter-op thread, and one heavy job. Sessions are not cached between jobs. Multimodal analysis releases the visual session before loading audio. A synthetic zero tensor checks numerical execution and output contracts; it does not test whether the model correctly detects real-world deepfakes.

Model state is session-specific. Installed weights begin as `Not Tested` (an explicit extra state to distinguish untested from unsupported). Model Management offers real CPU self-tests. Missing files are `Not Installed`; failed loading/inference is `Error`; a valid inference establishes `Ready`. `Loading` is shown during active session loading/inference. Last successful inference is stored in SQLite.

Updating a model requires a deliberate review of license, preprocessing, output semantics and graph shape, then a new pinned manifest and new tests. Do not substitute arbitrary ONNX weights without adapting and validating the contract.
