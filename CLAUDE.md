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
| qwen3.6:35b-a3b (MoE, ~28 GB) | — (PC only) | 262144 |
| ornith-1.5:35b (MoE) | — (PC only) | 262144 |
| qwen3.8:27b (Dense, ~29 GB) | 8192 | 196608 |

For qwen3.8 the limits apply to both the `-think` and the `-instruct` variant.

## Quantization per Machine

- `mac-m3-24gb/`: always use the **MLX** build of a model (`<size>-mlx`) — Apple Silicon native
- `pc-rtx5090-32gb/`: always use the **GGUF** build (`<size>-q4_K_M` or the model's `-it-q4_K_M` variant)
- If a model has no MLX build, it stays PC-only

## Required Parameters

`num_ctx` is mandatory in every Modelfile:

```
FROM <base-model>

PARAMETER num_ctx <value>
```

Sampling is pinned **only** when the vendor publishes recommended values for the model. Otherwise
it is left to the base model and the client — never invent values. Ollama accepts these keys as
`PARAMETER`: `temperature`, `top_p`, `top_k`, `min_p`, `repeat_penalty`, `repeat_last_n`,
`presence_penalty`, `frequency_penalty`, `num_ctx`, `num_predict`, `num_gpu`, `seed`, `stop`.

`presence_penalty` and `frequency_penalty` are Modelfile parameters, not API-only — verified on
Ollama 0.32.14, `ollama create` accepts them and `ollama show --parameters` lists them. When in
doubt about a key, test it with a throwaway `ollama create` instead of guessing.

Where sampling is pinned, list the `PARAMETER` lines in this order: `num_ctx`, `temperature`,
`top_p`, `top_k`, `min_p`, `presence_penalty`, `repeat_penalty`.

### Vendor recommendations

Qwen publishes these under HF names — `repetition_penalty` maps to Ollama's `repeat_penalty`, the
rest match one to one.

**qwen3.6** (single set, no separate thinking/non-thinking values — the alias therefore stays
`-moe`):

| temperature | top_p | top_k | min_p | presence_penalty | repeat_penalty |
|-------------|-------|-------|-------|------------------|----------------|
| 0.6 | 0.95 | 20 | 0.0 | 0.0 | 1.0 |

**qwen3.8**:

| Mode | temperature | top_p | top_k | min_p | presence_penalty | repeat_penalty |
|------|-------------|-------|-------|-------|------------------|----------------|
| Thinking | 1.0 | 0.95 | 20 | 0.0 | 0.0 | 1.0 |
| Instruct | 0.7 | 0.80 | 20 | 0.0 | 1.5 | 1.0 |

**ornith-1.5** has no published set of its own. It currently reuses the qwen3.6 values by
decision, not by vendor recommendation — replace them once the vendor publishes its own.

## Aliases

Models are created as `ollama create <model>-<size>-<moe|dense>`. The suffix names the
**architecture** from the context table above, not an intended use case:

- MoE build → `-moe` (e.g. `gemma4-26b-moe`, `qwen3.6-35b-moe`)
- Dense build → `-dense` (e.g. `gemma4-31b-dense`)

Exception: if a model publishes separate sampling sets for thinking and non-thinking mode, the
mode replaces the architecture suffix — `-think` / `-instruct` (e.g. `qwen3.8-27b-think`). Note
that the alias only pins the sampling; the mode itself is switched with `think` in the API or
`/set think` / `/set nothink` in the CLI.

## Repo Structure

- Always create files in **both** machine folders when adding or modifying a model
- Filename pattern: `<model-name>-<size>-<variant>[-<mode>].txt`, matching the Ollama tag plus the mode suffix where one exists (e.g. `gemma4-26b-mlx.txt` on Mac, `qwen3.8-27b-q4_K_M-think.txt` on PC)
- Never add a model file for only one machine

## README Conventions

- Keep the Models table in sync with any new `.txt` files added
- List `num_ctx` values for both machines in the table
- Include the download size of the build actually used per machine
- Add a note if a model is memory-constrained on Mac
- Keep the `ollama create` commands and the Copilot Chat model list on the alias scheme above
