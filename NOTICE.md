# Required notice and model terms

Required Notice: LocalSR Application Models — Copyright (c) 2026 Hermes Reisner (https://localsr.com, https://github.com/HerRei/localsr-app-models)

Licensor Line of Business: LocalSR local photo, camera RAW, and video restoration, super-resolution, and image-assessment software and services (https://localsr.com, https://github.com/HerRei/local-upscale)

## Scope and media output terms

All model checkpoints, learned weights, calibration files, and format conversions published in this repository and its releases are licensed under the [PolyForm Shield License 1.0.0](LICENSE) (`https://polyformproject.org/licenses/shield/1.0.0`), subject to the clarifications below:

1. **Covered work:** In `LICENSE`, "the software" includes the model weights, checkpoints, calibration tables, and any converted representations (such as `.safetensors`, `.onnx`, Core ML, LiteRT, or GGUF) made from them.
2. **Your photos and videos stay yours (commercial media outputs allowed):** Using these models inside official LocalSR releases to restore, score, or upscale your own or client photographs and videos does not compete with LocalSR. Hermes Reisner claims no rights in the images or videos you process, and you may publish, deliver, license, or sell those media outputs commercially without restriction.
3. **No competing products, hosted APIs, or model distillation:** Under the `Noncompete` and `Competition` sections of `LICENSE`, you may not bundle, redistribute, host, or expose these weights (or derivatives of them) in any competing photo or video upscaling, restoration, editing, or quality-scoring application, plugin, or hosted/API service — whether paid or free — and you may not use these weights or their outputs to train, fine-tune, or distill another machine-learning model without a separate written agreement from Hermes Reisner (`hermes.reisner@gmail.com`).

## Training provenance and third-party architecture credits

- **`localsr_faces_x1.safetensors` (LocalSR Faces, 1x face restoration):**
  - Network architecture: NAFNet width 32 (`17,111,907` parameters), following Liangyu Chen, Xiaojie Chu, Xiangyu Zhang, and Jian Sun, *Simple Baselines for Image Restoration* ([megvii-research/NAFNet](https://github.com/megvii-research/NAFNet), MIT License).
  - Training data: 50% public-domain portrait photographs of long-dead sitters (Library of Congress and Wikimedia Commons public-domain collections) and 50% synthetic faces generated with `Comfy-Org/Z-Image-Turbo` (Apache-2.0). No FFHQ, CelebA, WIDER FACE, or scraped contemporary portrait datasets were used, and no face-recognition network was used.
  - Loss networks: DINOv2 ViT-S/14 (Meta Platforms, Inc., Apache-2.0) was used as a training loss only and is not part of the exported checkpoint.

- **`localsr_diagnosis_v2.onnx` (LocalSR Photo Check v2, 9-crop noise & compression scorer):**
  - Network architecture: LocalSR Diagnosis v2 (`1,713,541` parameters, opset 17 ONNX), written from scratch for LocalSR.
  - Training data: [Phips/lucid-cc0-v2-hc](https://huggingface.co/datasets/Phips/lucid-cc0-v2-hc) CC0 photographs with synthetic camera ISP noise and JPEG/WebP/HEIC/AVIF compression degradations, calibrated against real noisy pairs (PolyU).
