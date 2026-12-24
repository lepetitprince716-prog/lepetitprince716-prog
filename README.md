### kefallrain (ZoeJoe)

I make image models run fast on 16 GB consumer GPUs and NVIDIA DGX Spark: MOSS-Image models that need 6 to 10 steps, ComfyUI nodes for speed and 4K upscaling, and quantized weights.

<p align="left">
  <a href="https://huggingface.co/kefallrain/moss-turbo-z3"><img src="https://img.shields.io/badge/dynamic/json?url=https://huggingface.co/api/models/kefallrain/moss-turbo-z3&query=$.downloads&label=moss-turbo-z3%20HF%20(30d)&color=FFD21E&logo=huggingface&logoColor=black" alt="moss-turbo-z3 HF Downloads"></a>
  <a href="https://huggingface.co/kefallrain/moss-sft-turbo-v1"><img src="https://img.shields.io/badge/dynamic/json?url=https://huggingface.co/api/models/kefallrain/moss-sft-turbo-v1&query=$.downloads&label=moss-sft-turbo%20HF%20(30d)&color=FFD21E&logo=huggingface&logoColor=black" alt="moss-sft-turbo-v1 HF Downloads"></a>
  <a href="https://doi.org/10.5281/zenodo.25059596"><img src="https://zenodo.org/badge/DOI/10.5281/zenodo.25059596.svg" alt="v1.0.0 Tech Report DOI"></a>
</p>

#### Projects

| Project | License | What it does |
|---|---|---|
| [moss-turbo-z3](https://github.com/lepetitprince716-prog/moss-turbo-z3) | Apache-2.0 | MOSS-Image-Base in 6 to 10 steps instead of 50: weights, workflows and training code ([weights](https://huggingface.co/kefallrain/moss-turbo-z3), [report](https://doi.org/10.5281/zenodo.25059596)) |
| [comfyui-moss-accel](https://github.com/lepetitprince716-prog/comfyui-moss-accel) | Apache-2.0 | ComfyUI nodes and a small LoRA that cut MOSS-Image-Base sampling from 16.4 s to 2.9 s on an RTX 5080, with a one-command installer |
| [comfyui-moss-sr](https://github.com/lepetitprince716-prog/comfyui-moss-sr) | Apache-2.0 | ComfyUI nodes that upscale MOSS-Image pictures from 1K to 2K or 4K. Making a picture and upscaling it to 4K takes 8.29 s (median) on an RTX 5080 with the models loaded and a slim text encoder |
| [moss-sft-turbo-v1](https://github.com/lepetitprince716-prog/moss-sft-turbo-v1) | Apache-2.0 | LoRA that runs the MOSS SFT image model in 8 steps ([weights](https://huggingface.co/kefallrain/moss-sft-turbo-v1)) |
| [comfyui-blackwell-accel](https://github.com/lepetitprince716-prog/comfyui-blackwell-accel) | MIT | ComfyUI nodes that speed up MOSS-Image and MiniMax-H3-Image on NVIDIA Blackwell GPUs, and a fast `.safetensors` loader for Linux |
| [agent-genops](https://github.com/lepetitprince716-prog/agent-genops) | Apache-2.0 | Skills and scripts that let a coding agent run image generation in your local ComfyUI |

#### Upstream pull requests

- [`Comfy-Org/ComfyUI#18101`](https://github.com/Comfy-Org/ComfyUI/pull/18101): Match dynamic ConvRot LoRA requantization to static patcher
- [`Comfy-Org/ComfyUI#18272`](https://github.com/Comfy-Org/ComfyUI/pull/18272): Fix stacked bypass LoRA overwriting and LIFO ejection order
- [`kohya-ss/musubi-tuner#1172`](https://github.com/kohya-ss/musubi-tuner/pull/1172): Preserve Krea2 text-fusion block names in `convert_lora`

<p align="center">
  <img src="https://huggingface.co/kefallrain/comfyui-moss-sr/resolve/main/assets/01-4k-pixel-seeded-1to1-showcase.png" alt="comfyui-moss-sr 1K to 4K 1:1 comparison" width="100%">
</p>

#### Links

- **Hugging Face (MOSS Turbo, EXL3, MXFP8, NVFP4, 4K SR weights)**: https://huggingface.co/kefallrain
- **Civitai (open style LoRAs, Turbo checkpoints & articles)**: https://civitai.com/user/ZoeJoe
- **ModelScope (CN mirror)**: https://www.modelscope.cn/models/mypr1nce/moss-turbo-z3
- **X / Twitter (benchmarks & 1:1 visual notes)**: https://x.com/kefallrain
- **Ko-fi (high-res galleries & optional tip jar)**: https://ko-fi.com/zoejoe
