# LocalSR application models

By Hermes Reisner · [localsr.com](https://localsr.com)

Feature-specific checkpoints trained for [LocalSR](https://localsr.com) ([source](https://github.com/HerRei/local-upscale)), starting with `0.7.0`.

LocalSR's general-purpose 4x `PULSE` upscalers (`Photo S`, `Photo M`, `Anime S`, and `Illustration S`) live in [HerRei/localsr-models](https://github.com/HerRei/localsr-models) under `CC BY 4.0`. This repository holds the checkpoints built specifically for LocalSR's restoration and inspection steps.

## Release v1

| Model | File | Size | Parameters | Role in LocalSR |
|---|---|---|---|---|
| **LocalSR Faces** | [`localsr_faces_x1.safetensors`](https://github.com/HerRei/localsr-app-models/releases/download/v1/localsr_faces_x1.safetensors) | 68.5 MB (`68,510,420` B) | 17.11M (NAFNet-w32) | `Faces` step (`1x` aligned `512x512` face restoration) |
| **LocalSR Photo Check v2** | [`localsr_diagnosis_v2.onnx`](https://github.com/HerRei/localsr-app-models/releases/download/v1/localsr_diagnosis_v2.onnx) | 7.0 MB (`6,958,397` B) | 1.71M (ONNX opset 17) | `Suggestions` step (`9`-crop sensor noise and codec damage scorer) |

Check every download against [`SHA256SUMS`](SHA256SUMS). Per-model metadata and calibration curves are in [`cards/`](cards/).

## Models in detail

### LocalSR Faces (`localsr_faces_x1.safetensors`)

- **Contract:** Takes a single face aligned to the standard 5-point `512x512` template (`RGB` float32 in `[0, 1]`) and returns a restored `512x512` crop (`1x`). LocalSR detects and aligns faces locally with MediaPipe's Apache-2.0 Face Landmarker bundle and blends the restored crop back into the image at the user's chosen strength (default `70%`). Loads in `spandrel >= 0.4.2` as `NAFNet` (`supports_half = False`).
- **Provenance:** Trained for `40,000` steps from a pilot run on public-domain historical portraits (`50%`) and `Z-Image-Turbo` (Apache-2.0) synthetic portraits (`50%`), with blur, downsampling, sensor noise, film grain, colour cast, and JPEG degradations. No FFHQ or non-commercial portrait dataset was used.
- **Measurements:** Preferred `24:5` over the pilot baseline in blind comparison; on an Apple M1 Pro GPU (`fp32`), median inference time is `0.25 s` for 1 face (`1.18 GB` peak driver memory) and `0.83 s` for a batch of 4 (`3.33 GB`).

### LocalSR Photo Check v2 (`localsr_diagnosis_v2.onnx`)

- **Contract:** Jointly inspects nine native-resolution crops from a photograph (`NoisePhysicsBranch + PhaseBranch + 2-layer cross-crop attention`) on CPU through ONNX Runtime in well under a second, paired with pixel/quantisation-table rules and the knot calibration in [`cards/calibration-with-v2-seed1.json`](cards/calibration-with-v2-seed1.json).
- **Provenance & gates:** Trained solely on CC0 photographs (`Phips/lucid-cc0-v2-hc`) with simulated ISP noise and JPEG, WebP, HEIC, and AVIF compression. Reaches `0.94` AUROC on real PolyU camera noise, `45/45` on the clean-photo guard (no false-positive fix suggestions on clean images), and `0.92` Spearman rank correlation on JPEG compression severity (`fp32` ONNX parity max abs diff `3.8e-6`).

## Licence

Copyright (c) 2026 Hermes Reisner. Licensed under the **[PolyForm Shield License 1.0.0](LICENSE)** — see [`NOTICE.md`](NOTICE.md) for the required notice, third-party credits, and media output clarifications:

- **Free for your photos and videos (including commercial client work):** Restoring or upscaling images and videos in LocalSR does not compete with LocalSR. You keep full rights to your processed images and videos and may publish or sell them commercially.
- **No competing apps, plugins, hosted APIs, or distillation:** You may not bundle, redistribute, or host these checkpoints in any competing upscaling, restoration, editing, or image-scoring software, plugin, or API service (paid or free), or use them or their outputs to train or distill another model, without written permission (`hermes.reisner@gmail.com`).
