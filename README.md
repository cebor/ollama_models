# ollama-modelfiles

Ollama Modelfile collection for local AI coding workflows, optimized for two machines.

## Hardware

| Machine | Chip | RAM | VRAM |
|---------|------|-----|------|
| MacBook | Apple M3 | 24 GB Unified Memory | — |
| PC | NVIDIA RTX 5090 | 64 GB RAM | 32 GB VRAM |

## Models

On the Mac the MLX builds are used (Apple Silicon native), on the PC the GGUF quantizations.

| Model | Type | Mac tag | PC tag | Size | Mac ctx | PC ctx |
|-------|------|---------|--------|------|---------|--------|
| gemma4:26b | MoE | `26b-mlx` | `26b-a4b-it-q4_K_M` | ~18 GB | 16384 | 131072 |
| gemma4:31b | Dense | `31b-mlx` | `31b-it-q4_K_M` | ~19–20 GB | 8192 | 65536 |
| qwen3.6:35b-a3b | MoE | — | `35b-a3b-q4_K_M` | ~28 GB | — | 262144 |
| ornith-1.5:35b | MoE | — | `35b` | ? | — | 262144 |
| qwen3.8:27b | Dense | `27b-mlx` | `27b-q4_K_M` | ~29 GB | 8192 | 196608 |

qwen3.8 exists as two aliases — `-think` and `-instruct` — sharing the same build and context length but pinning the sampling values Qwen recommends per mode.


## Setup

### Mac Setup
```bash
# gemma4 — architecture suffix, no sampling pinned
ollama create gemma4-26b-moe -f ./mac-m3-24gb/gemma4-26b-mlx.txt
ollama create gemma4-31b-dense -f ./mac-m3-24gb/gemma4-31b-mlx.txt

# qwen3.8 — mode suffix, sampling pinned per mode
ollama create qwen3.8-27b-think -f ./mac-m3-24gb/qwen3.8-27b-mlx-think.txt
ollama create qwen3.8-27b-instruct -f ./mac-m3-24gb/qwen3.8-27b-mlx-instruct.txt

ollama list
```

### PC Setup
```bash
# gemma4 — architecture suffix, no sampling pinned
ollama create gemma4-26b-moe -f ./pc-rtx5090-32gb/gemma4-26b-a4b-it-q4_K_M.txt
ollama create gemma4-31b-dense -f ./pc-rtx5090-32gb/gemma4-31b-it-q4_K_M.txt

# qwen3.6 — architecture suffix, single pinned sampling set
ollama create qwen3.6-35b-moe -f ./pc-rtx5090-32gb/qwen3.6-35b-a3b-q4_K_M.txt

# ornith-1.5 — architecture suffix, sampling copied from qwen3.6
ollama create ornith-1.5-35b-moe -f ./pc-rtx5090-32gb/ornith-1.5-35b.txt

# qwen3.8 — mode suffix, sampling pinned per mode
ollama create qwen3.8-27b-think -f ./pc-rtx5090-32gb/qwen3.8-27b-q4_K_M-think.txt
ollama create qwen3.8-27b-instruct -f ./pc-rtx5090-32gb/qwen3.8-27b-q4_K_M-instruct.txt

ollama list
```

## Repository Structure
```
ollama-modelfiles/
├── README.md
├── mac-m3-24gb/
│   ├── gemma4-26b-mlx.txt
│   ├── gemma4-31b-mlx.txt
│   ├── qwen3.8-27b-mlx-instruct.txt
│   └── qwen3.8-27b-mlx-think.txt
├── pc-rtx5090-32gb/
│   ├── gemma4-26b-a4b-it-q4_K_M.txt
│   ├── gemma4-31b-it-q4_K_M.txt
│   ├── ornith-1.5-35b.txt
│   ├── qwen3.6-35b-a3b-q4_K_M.txt
│   ├── qwen3.8-27b-q4_K_M-instruct.txt
│   └── qwen3.8-27b-q4_K_M-think.txt
└── scripts/
    └── ollama-network-expose.ps1
```

## Parameters

| Parameter | Value | Description |
|-----------|-------|-------------|
| `num_ctx` | varies by model/hardware | Maximum context length in tokens |

Sampling is only pinned where the vendor publishes recommended values — currently both Qwen models, plus ornith-1.5 by hand:

| Parameter | qwen3.6 | ornith-1.5 | qwen3.8 `-think` | qwen3.8 `-instruct` |
|-----------|---------|------------|------------------|---------------------|
| `temperature` | 0.6 | 0.6 | 1.0 | 0.7 |
| `top_p` | 0.95 | 0.95 | 0.95 | 0.8 |
| `top_k` | 20 | 20 | 20 | 20 |
| `min_p` | 0.0 | 0.0 | 0.0 | 0.0 |
| `presence_penalty` | 0.0 | 0.0 | 0.0 | 1.5 |
| `repeat_penalty` | 1.0 | 1.0 | 1.0 | 1.0 |

ornith-1.5 has no vendor-published set — it reuses the qwen3.6 values by decision.

For qwen3.8 the alias only selects the sampling values, it does not switch the mode. Thinking is toggled with `think` in the API or `/set think` / `/set nothink` in the CLI.

For gemma4 no sampling is pinned — it stays with the base model or the client.

## VS Code Copilot Chat

After setup, select the desired model in Copilot Chat:
- `gemma4-26b-moe`
- `gemma4-31b-dense`
- `qwen3.6-35b-moe` *(PC only)*
- `ornith-1.5-35b-moe` *(PC only)*
- `qwen3.8-27b-think`
- `qwen3.8-27b-instruct`

## Scripts

| Script | Platform | Description |
|--------|----------|-------------|
| `scripts/ollama-network-expose.ps1` | Windows (PowerShell) | Exposes the Ollama API on the local network |

```powershell
# Run from repo root in an elevated PowerShell session
powershell -ExecutionPolicy Bypass -File .\scripts\ollama-network-expose.ps1
```
