# Ollama Modelfile Conventions

This repo holds Ollama Modelfiles for two local machines. Follow these conventions when
creating, editing, or reviewing a Modelfile (`.txt`) or the README.

## Hardware Specs (source of truth)

| Machine | Folder | RAM | VRAM |
|---------|--------|-----|------|
| MacBook M3 | `mac-m3-24gb/` | 24 GB Unified Memory | — |
| PC RTX 5090 | `pc-rtx5090-32gb/` | 64 GB RAM | 32 GB VRAM |

## Context Window Limits

Never exceed these values. They are derived from available memory.

| Model | mac-m3-24gb | pc-rtx5090-32gb |
|-------|-------------|-----------------|
| gemma4:26b (MoE, ~18 GB) | 16384 | 131072 |
| gemma4:31b (Dense, ~19–20 GB) | 8192 | 65536 |
| qwen3.6:35b-a3b (MoE, ~24 GB) | — (PC only) | 131072|
| qwen3.8:27b (Dense, ~24 GB) | 8192 | 196608 |

## Quantization per Machine

- `mac-m3-24gb/`: always use the **MLX** build of a model (`<size>-mlx`) — Apple Silicon native
- `pc-rtx5090-32gb/`: always use the **GGUF** build (`<size>-q4_K_M` or the model's `-it-q4_K_M` variant)
- If a model has no MLX build, it stays PC-only

## Required Parameters

A Modelfile contains exactly this — nothing else:

```
FROM <base-model>

PARAMETER num_ctx <value>
```

No further `PARAMETER` lines. Sampling (temperature, repeat penalty, top_p, ...) is left to
the base model and the client, so it is never pinned here.

## Aliases

Models are created as `ollama create <model>-<size>-<moe|dense>`. The suffix names the
**architecture** from the context table above, not an intended use case:

- MoE build → `-moe` (e.g. `gemma4-26b-moe`, `qwen3.6-35b-moe`)
- Dense build → `-dense` (e.g. `gemma4-31b-dense`, `qwen3.8-27b-dense`)

## Repo Structure

- Always create files in **both** machine folders when adding or modifying a model
- Filename pattern: `<model-name>-<size>-<variant>.txt`, matching the Ollama tag (e.g. `gemma4-26b-mlx.txt` on Mac, `gemma4-26b-a4b-it-q4_K_M.txt` on PC)
- Never add a model file for only one machine

## README Conventions

- Keep the Models table in sync with any new `.txt` files added
- List `num_ctx` values for both machines in the table
- Include the download size of the build actually used per machine
- Add a note if a model is memory-constrained on Mac
- Keep the `ollama create` commands and the Copilot Chat model list on the alias scheme above
