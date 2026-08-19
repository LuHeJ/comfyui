# ComfyUI MiniMax H3 工作流

MiniMax H3 Director 视频生成工作流集合。

## 目录结构

- `工作流/` — 工作流 JSON 文件
  - `minimax_h3_director_external_groups_r2v.json` — 参考主体生视频（外部分组）
  - `minimax_h3_director_external_groups_i2v.json` — 图生视频（外部分组）
  - `minimax_h3_director_r2v.json` — 参考主体生视频
  - `minimax_h3_director_v2v.json` — 视频生视频
  - `minimax_h3_director_rv2v.json` — 参考视频生视频
  - `minimax_h3_director_fl2v.json` — 首尾帧生视频
  - `minimax_h3_director_二采.json` — 二次采样
  - `minimax_h3_director_二采2.json` — 二次采样v2
  - `minimax_h3_director_二采_加速.json` — 二次采样（加速版）
  - `minimax_h3_director_加速版.json` — 加速版
  - `minimax_h3_director_加速版 (lora+sage) .json` — 加速版（LoRA+Sage）
  - `video_minimax_h3_i2v.json` — 图生视频
  - `video_minimax_h3_r2v.json` — 参考生视频
  - `video_minimax_h3_t2v.json` — 文生视频
- `加速轮子文件/` — Sage Attention 等加速依赖

## 所需插件

- [ComfyUI_MiniMaxH3_Director](https://github.com/AIMixer/ComfyUI_MiniMaxH3_Director)
- [ComfyUI-VideoHelperSuite](https://github.com/Kosinkadink/ComfyUI-VideoHelperSuite)
- [ComfyUI-KJNodes](https://github.com/kijai/ComfyUI-KJNodes)

## 所需模型

| 模型 | 目录 |
|------|------|
| `minimax_h3_fl2va_pruned_int8_convrot.safetensors` | `models/diffusion_models/` |
| `qwen3vl_32b_minimax_h3_nvfp4_awq.safetensors` | `models/text_encoders/` |
| `minimax_h3_video_vae_fp16.safetensors` | `models/vae/` |
| `minimax_h3_audio_vae_fp32.safetensors` | `models/vae/` |
