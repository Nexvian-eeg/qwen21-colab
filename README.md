# qwen21-colab-worker

Colab T4 上的 Qwen-Image-2.1 int4 出图 worker（ComfyUI，无隧道，ntfy 收发任务）。

- Notebook: `qwen21_colab_worker.ipynb`
- 打开：https://colab.research.google.com/github/Nexvian-eeg/qwen21-colab/blob/main/qwen21_colab_worker.ipynb
- 选 T4 GPU → Run all。10 分钟没任务自动关。

权重（不落盘持久存储，每次开机从 HF 直下约 12.4GB）：
| 文件 | 大小 | 放 ComfyUI 的哪 |
|---|---|---|
| qwen-image-2.1-Q4_K_M.gguf (unsloth) | 3.91GiB | models/diffusion_models/ |
| qwen3vl_8b_w4a8.safetensors (Comfy-Org) | 5.88GiB | models/text_encoders/ |
| qwen_image_2.1_vae_bf16.safetensors | 0.63GiB | models/vae/ |
| qwen_image_2.1_turbo_lora_avg_rank_178_bf16.safetensors | 0.85GiB | models/loras/ |
| bfs_head_v1.1_qwen_2.1.safetensors (BFS) | 0.24GiB | models/loras/ |

许可证：Qwen-Image-2.1 为 Qwen Research License（仅非商用）。
