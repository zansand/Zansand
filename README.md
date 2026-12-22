# ComfyUI workflows

Versioned home for Zantavious's image-generation work, so a good result can be reproduced months later.

## Layout
- `workflows/` — exported ComfyUI workflow JSON, one file per workflow, named by purpose (e.g. `portrait-skin-detail.json`)
- `loras/` — one note per LoRA: base model, trigger word, strength range that worked, source
- `prompts/` — prompt sets that produced keepers, with seed and sampler settings

## Rule of thumb
When a generation is worth keeping, save the workflow JSON + seed + LoRA strengths together. The image alone won't tell you how you got it.
