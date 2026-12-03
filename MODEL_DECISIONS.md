# Reviewed model decisions

Reviewed and tested on 21 November 2026. The local manifest and source snapshots preserve the exact evidence used. Upstream benchmark figures are not application measurements and are not advertised as this application's accuracy.

## Image: PE-Core Tiny

- Source: https://huggingface.co/Deckard618/imdet
- Revision: `17e493fd263f9195999d01dde1eee78ea8956638`
- File: `pe_tiny/model.onnx`, 12,509,961 bytes, Apache-2.0. Full license and NOTICE are preserved under `docs/sources/image/`.
- SHA-256: `87cf796d2ca7cd20039e17c4be40ff4559f58d16d29410e38e3fb8234e60c10e`
- Input: float32 `[1,3,256,256]`. EXIF orientation correction, RGB, shorter side resized to 256 with bilinear interpolation, centered 256 square, channels first, values divided by 255. No ImageNet normalization.
- Output: `logits`, shape `[1,2]`; index 0 fake, index 1 real. Numerically stable softmax produces displayed model scores.
- Selection: 6M-parameter lightweight encoder, no GPU or torch dependency, explicit input/output contract and license.
- Threshold: no calibrated decision threshold is supplied. Display preferred class, retain an Inconclusive forensic assessment. Do not label softmax values as reliable authenticity probabilities.
- Limits: center crop discards peripheral evidence; generator/domain shift, filters, compression and resizing affect scores. Image generation detection does not replace video face-manipulation detection.
- CPU execution verified. Public NASA photograph: fake model score 0.20028832, real-image model score 0.79971168. This is one runtime example, not an accuracy evaluation.

## Video: MTL Face Auth

- Source: https://huggingface.co/shahriarhd/mtl-face-auth
- Revision: `bbae7482f28a9d7142a8f122a3bce105106df669`
- File: `model_best.onnx`, 39,873,422 bytes. MIT declared in the model card; the repository has no separate LICENSE file. That provenance limitation is preserved here rather than inventing a license file.
- SHA-256: `e0223a229e2100def4c5d638bee16f8a385f048676c0ca155c5cb819ce50a138`
- EfficientNet-B2 backbone, temporal shifts, deepfake/spoof/temporal heads.
- Input: float32 `[1,8,3,224,224]`, RGB, mean `[.485,.456,.406]`, std `[.229,.224,.225]`.
- Output graph/config: `deepfake_logit`, `spoof_logit`, `temp_logit`; apply sigmoid once. The prose card mentions scores but its ONNX example and config explicitly name logits. Runtime output names are verified, avoiding accidental double sigmoid.
- Published thresholds: deepfake .6, presentation spoof .6, temporal .8. Only the deepfake threshold drives this application's manipulation flag. Other heads remain supplementary evidence.
- Local preparation: four-second windows, eight chronological samples, single-face Haar detection, eye-based roll correction, 12% crop margin, motion/scale rejection. At most 8 windows with default duration. No valid aligned sequence means no model inference and Inconclusive.
- Limit: exact source face alignment/crop details are not fully specified. The local preparation is an explicitly disclosed approximation, not a validated reproduction of the source benchmark. A repeated-photograph video exercises decoding/cropping/inference but does not validate natural-video detection accuracy. Multiple faces, unstable pose, missed eyes, short sequences or large motion reduce coverage.
- Sequence scores do not localize manipulation to a particular frame. Below threshold is Inconclusive, not proven authentic. Positive video-level flags mean at least one valid sequence crossed .6; no calibrated video-level probability is produced.
- CPU graph inference and a full decoded face-sequence fixture passed. Fixture maximum deepfake score: 0.09524626.

## Audio: AASIST

- Source: https://huggingface.co/SpeechAntiSpoofingBenchmarks/AASIST
- Architecture/reference: https://github.com/clovaai/aasist
- Revision: `16774d458d86d2a021ae31646c1bf66a5331b53e`
- File: `aasist.onnx`, 1,615,195 bytes, MIT; license preserved under `docs/sources/audio/`.
- SHA-256: `130e536266b7c537f9a13029e1612a9f392fd1cc827783683b6d1c062a3db5e1`
- Selected over larger SSL/wav2vec models because this approximately 0.298M-parameter model is practical on CPU. AASIST-L is not substituted.
- Reviewed the published exporter `trt_aasist.py` as text only. It exports a single `logits` tensor from the network. This application uses its ONNX file through CPU ONNX Runtime, not its TensorRT/CUDA wrapper.
- Input: mono float32 at 16 kHz; first 64,600 samples (4.0375 seconds), repeat-pad shorter nonempty recordings. This matches the source card and upstream `data_utils.pad()`. Stereo averages channels; SciPy polyphase resampling converts sample rates.
- Output: `logits` `[1,2]`. Upstream `data_utils.py` maps spoof=0, bona fide=1; upstream evaluation selects output column 1. Display both raw logits. The model card identifies the bona fide logit as the benchmark score: higher means more bona fide evidence.
- Threshold: none independently validated for this app. Preferred label is shown but the assessment remains Inconclusive. Do not convert raw logits to percentages. No speaker identification is attempted.
- Limits: only the first window is assessed, no speech activity detector, no identity inference; silence bypasses inference. Non-speech and modern unseen synthesis can produce misleading outputs. MP3 support depends on the installed decoder. The source's wide cross-dataset degradation makes strong authenticity claims unjustified.
- CPU graph inference and a public speech FLAC upload passed. Example raw logits: spoof -4.36511898, bona fide 2.71238780.

## Multimodal interpretation

No validated fusion model is provided by these sources. The application runs visual and audio pipelines sequentially, shows their outputs independently, and explicitly says that agreement is not established because the audio operating threshold is unvalidated. A combined flag reflects visual evidence only. Missing audio produces exactly `No usable audio track detected.` No averaging, invented certainty, fake attention maps, or generated heatmaps is used.

## Evaluation boundary

All three graphs are numerically executable on Windows CPU. This does not validate preprocessing equivalence across every source implementation, robustness, probability calibration or forensic accuracy. Representative consented/labeled image, natural-video and spoofed-speech datasets are still required before claiming performance metrics. Optional future Colab experiments could perform calibration and benchmark evaluation; Colab is not required to run the application.
