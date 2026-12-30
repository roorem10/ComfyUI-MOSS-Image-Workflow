# Native MOSS-Image for ComfyUI | v1.1

Three community text-to-image presets. Each uses built-in nodes and a single model dropdown. Start with **Quick Preview** to check your installation.

| Workflow | SFT model | Size | Steps | CFG | Sampler / scheduler | FLUX.2 VAE |
| --- | --- | --- | --- | --- | --- | --- |
| [Quick Preview](workflows/moss-image-quick-preview.json) | INT8 | 1024 x 1024 | 25 | 2.5 | er_sde / simple | Small |
| [Balanced](workflows/moss-image-balanced.json) | INT8 | 1920 x 1088 | 50 | 3 | euler / sgm_uniform | Full |
| [Cinematic](workflows/moss-image-cinematic.json) | BF16 | 2560 x 1088 | 50 | 3 | euler / sgm_uniform | Full |

The [original workflow link](workflows/moss-image-native-universal.json) opens Cinematic. All use batch 1, denoise 1, AuraFlow shift 5, flow sampling and negative-branch single layer 22. Quick Preview applies layer skipping over 0-50% of sampling. The others use 0-100%.

## Setup

1. Use [ComfyUI core 0.42.1](https://github.com/Comfy-Org/ComfyUI/releases/tag/v0.42.1) or newer. This version fixed MOSS template crashes.
2. Download the JSON using the file page's **Download raw file** button. Drag it into ComfyUI.
3. Use the embedded model links or install one checkpoint, the encoder and the matching VAE below. Restart ComfyUI if a file is missing from a dropdown.

| File | Folder under ComfyUI |
| --- | --- |
| [SFT INT8](https://huggingface.co/Comfy-Org/MOSS-Image/resolve/main/diffusion_models/moss_image_sft_int8_convrot.safetensors) or [SFT BF16](https://huggingface.co/Comfy-Org/MOSS-Image/resolve/main/diffusion_models/moss_image_sft_bf16.safetensors) | `models/diffusion_models/` |
| [Qwen 3.5 W4A8](https://huggingface.co/Comfy-Org/MOSS-Image/resolve/main/text_encoders/qwen3.5_9b_w4a8_gptq.safetensors) | `models/text_encoders/` |
| [Small VAE](https://huggingface.co/Comfy-Org/MOSS-Image/resolve/main/vae/flux2-vae_small.safetensors) or [Full VAE](https://huggingface.co/Comfy-Org/MOSS-Image/resolve/main/vae/flux2-vae.safetensors) | `models/vae/` |

Select the installed checkpoint in **01**, keep the encoder type at `moss_image` and click **Run**. Images appear under `output/moss-image/`. To compare checkpoints, keep everything else fixed and switch only **01**. [Base INT8 and BF16](https://huggingface.co/Comfy-Org/MOSS-Image/tree/main/diffusion_models) are optional.

## Reproduce the starting scene

All presets use fixed seed `608061515507312`, an empty negative prompt and this reconstructed positive prompt.

> A candid eye-level photograph inside a modern convenience store at night. One adult woman drawn in crisp cel-shaded anime style stands beside the glass drinks fridge. She wears a charcoal hoodie and pleated skirt, holds a small canned drink at eye level and carries a black shopping basket. She glances over her shoulder toward the camera. Colorful shelves blur in the left foreground. Cool fluorescent ceiling lights reflect in the glass and polished floor. Keep the store photorealistic, with believable reflections, contact shadows and perspective. Only the woman is illustrated.

The original screenshot shows 2560 x 1440. It does not show the full prompt or seed for the example below. Expect differences in framing and details. The [original action scene prompts](examples/original-action.md) remain available for Cinematic.

![Earlier convenience store example](assets/example-output.png)

<details>
<summary>Earlier workflow screenshot</summary>

![Original ComfyUI graph](assets/workflow-screenshot.png)

</details>

## Troubleshooting

- **Out of memory** - Use Quick Preview at 768 x 768 with batch 1. Close other GPU-heavy programs.
- **Missing model** - Check the folder, exact filename and loader selection. Quick Preview uses the small VAE.
- **Invalid encoder type** - Update ComfyUI core and reselect `moss_image`.
- **Noise instead of an image** - Check the VAE and restore ModelSamplingAuraFlow with shift 5 and flow sampling. Remove any SD3 sampling replacement.

Earlier tests on an RTX 5080 (16 GB VRAM, 32 GB system RAM) at 2560 x 1440 took about one minute for INT8 and three to four minutes for BF16. These timings predate the v1.1 presets. Lettering, anatomy and object contact can vary.

## More workflows and credits

Comfy-Org provides separate examples for [layout control](https://github.com/Comfy-Org/workflow_templates/blob/0b7d926a3ea5e40a26e930dae06813d79c572b45/templates/image_moss_image_t2i_bboxes.json), [image editing](https://github.com/Comfy-Org/workflow_templates/blob/0b7d926a3ea5e40a26e930dae06813d79c572b45/templates/image_moss_image_edit.json) and [color and depth control](https://github.com/Comfy-Org/workflow_templates/blob/0b7d926a3ea5e40a26e930dae06813d79c572b45/templates/image_moss_image_color_depth_control.json). Check their model requirements before use.

Quick Preview adapts [Comfy-Org's example](https://github.com/Comfy-Org/workflow_templates/blob/0b7d926a3ea5e40a26e930dae06813d79c572b45/templates/image_moss_image_t2i.json) with layer skipping enabled. See [OpenMOSS](https://github.com/OpenMOSS/MOSS-Image), [native integration](https://github.com/Comfy-Org/ComfyUI/pull/17095) and [model files](https://huggingface.co/Comfy-Org/MOSS-Image). This community workflow was prepared with ChatGPT assistance. No weights are bundled. Model licenses apply.
