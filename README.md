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
| ornith-1.5:35b | MoE | — | `35b` | ~26 GB | — | 262144 |
| qwen3.8:27b | Dense | `27b-mlx` | `27b-q4_K_M` | ~29 GB | 8192 | 196608 |
| qwen4:35b-a3b | MoE | — | `35b-a3b-q4_K_M` | ~37 GB | — | 262144 |

qwen3.8 and qwen4 exist as two aliases each — `-think` and `-instruct` — sharing the same build and context length but pinning the sampling values Qwen recommends per mode.

qwen4 is PC only: its smallest MLX build (`35b-a3b-nvfp4`, 36 GB) does not fit the Mac's 24 GB. On the PC, 262144 is the largest context that still runs 100% on the GPU.

## Setup

### Mac Setup
```bash
# qwen3.8 — mode suffix, sampling pinned per mode
ollama create qwen3.8-27b-think -f ./mac-m3-24gb/qwen3.8-27b-mlx-think.txt
ollama create qwen3.8-27b-instruct -f ./mac-m3-24gb/qwen3.8-27b-mlx-instruct.txt

ollama list
```

### PC Setup
```bash
# ornith-1.5 — architecture suffix, sampling pinned by hand
ollama create ornith-1.5-35b-moe -f ./pc-rtx5090-32gb/ornith-1.5-35b.txt

# qwen3.8 — mode suffix, sampling pinned per mode
ollama create qwen3.8-27b-think -f ./pc-rtx5090-32gb/qwen3.8-27b-q4_K_M-think.txt
ollama create qwen3.8-27b-instruct -f ./pc-rtx5090-32gb/qwen3.8-27b-q4_K_M-instruct.txt

# qwen4 — mode suffix, sampling pinned per mode
ollama create qwen4-35b-a3b-think -f ./pc-rtx5090-32gb/qwen4-35b-a3b-q4_K_M-think.txt
ollama create qwen4-35b-a3b-instruct -f ./pc-rtx5090-32gb/qwen4-35b-a3b-q4_K_M-instruct.txt

ollama list
```

## Repository Structure
```
ollama-modelfiles/
├── README.md
├── mac-m3-24gb/
│   ├── qwen3.8-27b-mlx-instruct.txt
│   └── qwen3.8-27b-mlx-think.txt
├── pc-rtx5090-32gb/
│   ├── ornith-1.5-35b.txt
│   ├── qwen3.8-27b-q4_K_M-instruct.txt
│   ├── qwen3.8-27b-q4_K_M-think.txt
│   ├── qwen4-35b-a3b-q4_K_M-instruct.txt
│   └── qwen4-35b-a3b-q4_K_M-think.txt
└── scripts/
    └── ollama-network-expose.ps1
```

## Parameters

| Parameter | Value | Description |
|-----------|-------|-------------|
| `num_ctx` | varies by model/hardware | Maximum context length in tokens |

Sampling is only pinned where the vendor publishes recommended values — currently qwen3.8 and qwen4 (same values), plus ornith-1.5 by hand:

| Parameter | ornith-1.5 | qwen3.8 / qwen4 `-think` | qwen3.8 / qwen4 `-instruct` |
|-----------|------------|------------------|---------------------|
| `temperature` | 0.6 | 1.0 | 0.7 |
| `top_p` | 0.95 | 0.95 | 0.8 |
| `top_k` | 20 | 20 | 20 |
| `min_p` | 0.0 | 0.0 | 0.0 |
| `presence_penalty` | 0.0 | 0.0 | 1.5 |
| `repeat_penalty` | 1.0 | 1.0 | 1.0 |

ornith-1.5 has no vendor-published set — the values above are pinned by hand and reused across its variants.

For qwen3.8 and qwen4 the alias only selects the sampling values, it does not switch the mode. Thinking is toggled with `think` in the API or `/set think` / `/set nothink` in the CLI.

## VS Code Copilot Chat

After setup, select the desired model in Copilot Chat:
- `ornith-1.5-35b-moe` *(PC only)*
- `qwen3.8-27b-think`
- `qwen3.8-27b-instruct`
- `qwen4-35b-a3b-think` *(PC only)*
- `qwen4-35b-a3b-instruct` *(PC only)*

## Scripts

| Script | Platform | Description |
|--------|----------|-------------|
| `scripts/ollama-network-expose.ps1` | Windows (PowerShell) | Exposes the Ollama API on the local network |

```powershell
# Run from repo root in an elevated PowerShell session
powershell -ExecutionPolicy Bypass -File .\scripts\ollama-network-expose.ps1
```
