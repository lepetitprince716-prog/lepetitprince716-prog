### kefallrain (ZoeJoe)

I build and maintain open-weight diffusion distillation, INT8/MXFP8/NVFP4/EXL3 quantization pipelines, fast ComfyUI inference & 1K-to-4K super-resolution nodes, and local generative-model developer tooling for 16 GB consumer GPUs and NVIDIA DGX Spark.

<p align="left">
  <a href="https://huggingface.co/kefallrain/moss-turbo-z3"><img src="https://img.shields.io/badge/dynamic/json?url=https://huggingface.co/api/models/kefallrain/moss-turbo-z3&query=$.downloads&label=moss-turbo-z3%20HF%20(30d)&color=FFD21E&logo=huggingface&logoColor=black" alt="moss-turbo-z3 HF Downloads"></a>
  <a href="https://huggingface.co/kefallrain/moss-sft-turbo-v1"><img src="https://img.shields.io/badge/dynamic/json?url=https://huggingface.co/api/models/kefallrain/moss-sft-turbo-v1&query=$.downloads&label=moss-sft-turbo%20HF%20(30d)&color=FFD21E&logo=huggingface&logoColor=black" alt="moss-sft-turbo-v1 HF Downloads"></a>
  <a href="https://doi.org/10.5281/zenodo.25059596"><img src="https://zenodo.org/badge/DOI/10.5281/zenodo.25059596.svg" alt="v1.0.0 Tech Report DOI"></a>
</p>

#### Flagship Open-Source Repositories

| Project | License | What it does |
|---|---|---|
| [moss-turbo-z3](https://github.com/lepetitprince716-prog/moss-turbo-z3) | Apache-2.0 | 10-step CFG-free distillation for `MOSS-Image-Base`, with PyTorch training code, Regular-Hadamard H256 INT8 quantization, CPU export tools, and ComfyUI workflows ([HF Weights](https://huggingface.co/kefallrain/moss-turbo-z3), [Zenodo DOI](https://doi.org/10.5281/zenodo.25059596)) |
| [comfyui-moss-accel](https://github.com/lepetitprince716-prog/comfyui-moss-accel) | Apache-2.0 | Zero-training ComfyUI acceleration nodes for MOSS-Image (`tcfg_20`, `24-NFE AB2`, `fast_50`) and slim Qwen3.5-9B text encoder loaders |
| [comfyui-moss-sr](https://github.com/lepetitprince716-prog/comfyui-moss-sr) | Apache-2.0 | Fast 1K-to-2K and 1K-to-4K super-resolution nodes and workflows for MOSS-Image-Base Turbo v1 (`8.29 s` median 4K on RTX 5080 16 GB, LoRA-safe) |
| [moss-sft-turbo-v1](https://github.com/lepetitprince716-prog/moss-sft-turbo-v1) | Apache-2.0 | 8-step CFG-free acceleration LoRA for the 5B MOSS SFT image transformer ([HF Weights](https://huggingface.co/kefallrain/moss-sft-turbo-v1)) |
| [comfyui-blackwell-accel](https://github.com/lepetitprince716-prog/comfyui-blackwell-accel) | MIT | Bit-exact Triton ComfyUI acceleration node and Linux `O_DIRECT` safetensors loader for NVIDIA Blackwell (SM120/SM121) |
| [agent-genops](https://github.com/lepetitprince716-prog/agent-genops) | Apache-2.0 | Agent-first methods, skills, and zero-custom-node ComfyUI starter workflows for running and debugging local image/video models |

#### Selected Upstream Pull Requests

- [`Comfy-Org/ComfyUI#18101`](https://github.com/Comfy-Org/ComfyUI/pull/18101) — Match dynamic ConvRot LoRA requantization to static patcher
- [`Comfy-Org/ComfyUI#18272`](https://github.com/Comfy-Org/ComfyUI/pull/18272) — Fix stacked bypass LoRA overwriting and LIFO ejection order
- [`kohya-ss/musubi-tuner#1172`](https://github.com/kohya-ss/musubi-tuner/pull/1172) — Preserve Krea2 text-fusion block names in `convert_lora`

<p align="center">
  <img src="https://huggingface.co/kefallrain/comfyui-moss-sr/resolve/main/assets/01-4k-pixel-seeded-1to1-showcase.png" alt="comfyui-moss-sr 1K to 4K 1:1 comparison" width="100%">
</p>

#### Open Weights, Benchmarks & Links

- **Hugging Face (MOSS Turbo, EXL3, MXFP8, NVFP4, 4K SR weights)**: https://huggingface.co/kefallrain
- **Civitai (open style LoRAs, Turbo checkpoints & articles)**: https://civitai.com/user/ZoeJoe
- **ModelScope (CN mirror)**: https://www.modelscope.cn/models/mypr1nce/moss-turbo-z3
- **X / Twitter (benchmarks & 1:1 visual notes)**: https://x.com/kefallrain
- **Ko-fi (high-res galleries & optional tip jar)**: https://ko-fi.com/zoejoe
