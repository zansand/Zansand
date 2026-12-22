# FLUX.1 + sirio_skin_tex_v1 starter workflow

Load `flux1-sirio-skin-starter.json` in ComfyUI (drag it onto the canvas, or Workflow > Open).

## Models it expects

- `models/diffusion_models/flux1-dev.safetensors`
- `models/text_encoders/clip_l.safetensors`
- `models/text_encoders/t5xxl_fp16.safetensors` — if VRAM is tight, swap in an fp8 T5 in the DualCLIPLoader node
- `models/vae/ae.safetensors`
- `models/loras/sirio_skin_tex_v1.safetensors`

If your files have different names, pick yours in each loader node — the wiring stays the same.

## Settings baked in

- Trigger word: **ZANTAVIOUS** — keep it at the start of the prompt
- LoRA strength: **0.7** to start. No recommended strength was stored in the LoRA file, so run the same seed at 0.4 / 0.6 / 0.8 / 1.0 and keep the strength with real texture but no waxiness.
- Size: 1024 × 1024
- Steps: 20, CFG 1.0, sampler `euler`, scheduler `simple`, FLUX guidance 3.5
- Seed: fixed at 42, so strength changes are the only variable while testing
- Starter prompt: `ZANTAVIOUS, close-up portrait photograph, natural skin texture, visible pores, soft window light, detailed skin, sharp focus, photorealistic` — keep the trigger word, replace the rest with your own subject/scene

## After testing

Note the winning strength in `loras/sirio_skin_tex_v1.md`, then set the KSampler seed control to randomize for normal use.
