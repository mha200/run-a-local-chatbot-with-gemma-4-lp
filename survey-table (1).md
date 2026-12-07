# Open Weights Model Survey

**Survey date:** 7 December 2026 (a snapshot; open weights models change fast)

**Method:**
- 4-bit size ≈ 0.6 GB × total parameters (in billions).
- Memory needed = 4-bit size × 1.25 (a quarter extra for conversation context).
- Smallest reference device = the first device, smallest to largest, where the memory needed stays at or below **80%** of the device's memory. That leaves room for the operating system and longer conversations. If no device meets 80%, the table names the smallest device that holds the model at all and marks it *tight*.

Device ladder, smallest to largest: Office PC (CPU) → Mac 16 GB → RTX 4090 24 GB → Mac 32 GB / RTX 5090 32 GB → Mac 64 GB → DGX Spark / Mac 128 GB → Two DGX Sparks / Mac 256 GB.

**Rule check:** Gemma 4 E4B stores 8B parameters, so the rule predicts 8 × 0.6 = 4.8 GB. The real `gemma-4-E4B-it-Q4_0.gguf` file in `ggml-org/gemma-4-E4B-it-GGUF` is 4.59 GB (checked on Hugging Face on the survey date). The rule is close and errs slightly high.

| Model | Hugging Face id | Type | Total params | Active params | 4-bit file size (est.) | Memory needed (+25%) | Smallest reference device |
|---|---|---|---|---|---|---|---|
| Qwen3.5 0.8B | Qwen/Qwen3.5-0.8B | Dense | 0.8B (0.9B incl. vision) | 0.8B | ~0.5 GB | ~0.7 GB | Office PC, CPU only |
| Gemma 4 E4B | google/gemma-4-E4B-it | Dense, per-layer embeddings | 8B | 4.5B effective | ~4.8 GB (actual 4.59 GB) | ~6 GB | Mac 16 GB (or any 16 GB laptop) |
| Qwen3.8 27B | Qwen/Qwen3.8-27B | Dense | 27B | 27B | ~16 GB | ~20 GB | Mac 32 GB or RTX 5090 (on an RTX 4090 it would use 85% of memory) |
| Gemma 4 31B | google/gemma-4-31B-it | Dense | 30.7B | 30.7B | ~18 GB | ~23 GB | Mac 32 GB or RTX 5090 (on an RTX 4090 it would use 96% of memory) |
| Qwen3.8 Flash Next | Qwen/Qwen3.8-Flash-Next | MoE | 180B (125B main + 51B n-gram embeddings + 4B MTP) | 6B | ~108 GB | ~135 GB | Two DGX Sparks or Mac 256 GB * |
| DeepSeek V4 Flash 0731 | deepseek-ai/DeepSeek-V4-Flash-0731 | MoE | 284B (HF file metadata: 304B) | 13B | ~170 GB | ~213 GB | Two DGX Sparks or Mac 256 GB (*tight*, 83%) |
| GLM 5.3 Flash | zai-org/GLM-5.3-Flash | MoE | 320B | 18B | ~192 GB | ~240 GB | Two DGX Sparks or Mac 256 GB (*tight*, 94%) |
| GLM 5.3 | zai-org/GLM-5.3 | MoE | 753B | ~40B | ~452 GB | ~565 GB | none |
| Kimi K3 | moonshotai/Kimi-K3 | MoE | 2.8T | 104B | ~1,680 GB | ~2,100 GB | none |

## Notes

- **Read the model card, not just the badge.** Qwen3.8 Flash Next's benchmark table says "125B", but the card's overview adds a 51B n-gram embedding table and a 4B MTP module: 125 + 51 + 4 = 180B, which matches the 180B badge. All of it has to be loaded into memory.
- **Sources for active counts not shown on the HF card:** DeepSeek V4 Flash (13B) is confirmed in the benchmark table on the Qwen3.8 Flash Next card and by DeepSeek's release notes. GLM 5.3 (~40B) comes from NVIDIA's model card.
- **MoE models:** the *total* parameter count sets the memory needed, because all the experts must be loaded. The *active* parameter count sets the speed.
- \* **Qwen3.8 Flash Next offload option:** its 51B n-gram table can live in ordinary CPU RAM. Then the GPU or unified memory needs about 125 × 0.6 × 1.25 ≈ 94 GB, which would fit a single DGX Spark or a Mac 128 GB. The table uses the strict rule (all weights in fast memory).
- **Why 80%:** if a model runs out of GPU memory, it fails instead of just slowing down. On a Mac, the operating system also takes part of the unified memory. The 27B Qwen and the 31B Gemma both technically fit an RTX 4090's 24 GB, but they would leave too little room, so the 32 GB devices are the safe choice.
- **Real files are a little bigger in some packagings.** For example, the Docker Hub package of Gemma 4 E4B is about 6 GB, and the GGUF `Q4_0` file is 4.59 GB. None of these differences change a device placement.
