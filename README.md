# Pluto Photos — Downloadable Models

Optional, on-demand ML model assets for [Pluto Photos](https://github.com/jay-harb-repo/pluto-photos), fetched by the app itself (never bundled in the installer). Nothing here is meant to be downloaded manually — the app verifies each file against the `manifest.json` in the corresponding release before use.

## Enhanced Remove Object fill (RORem)

Release: [`rorem-onnx-int8-v1`](../../releases/tag/rorem-onnx-int8-v1) — [RORem](https://huggingface.co/LetsThink/RORem) (CVPR 2025, Apache-2.0), an SDXL-inpainting fine-tune specialized for object removal, fused with a 4-step LCM LoRA and exported to ONNX with the UNet's Conv+MatMul weights int8-quantized (~2.6GB total, down from ~4.9GB at fp16, no measured quality loss). `unet.onnx.data` ships split into `.part0`/`.part1` chunks (GitHub's 2GiB per-asset limit); the app downloads, verifies, and reassembles them automatically.
