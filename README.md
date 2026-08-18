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
| qwen3.6:35b-a3b | MoE | — | `35b-a3b-q4_K_M` | ~24 GB | — | 131072 |
| qwen3.8:27b | Dense | `27b-mlx` | `27b-q4_K_M` | ~24 GB | 8192 | 196608 |


## Setup

### Mac Setup
```bash
# Create custom configs
ollama create gemma4-26b-moe -f ./mac-m3-24gb/gemma4-26b-mlx.txt
ollama create gemma4-31b-dense -f ./mac-m3-24gb/gemma4-31b-mlx.txt
ollama create qwen3.8-27b-dense -f ./mac-m3-24gb/qwen3.8-27b-mlx.txt
ollama list
```

### PC Setup
```bash
# Create custom configs
ollama create gemma4-26b-moe -f ./pc-rtx5090-32gb/gemma4-26b-a4b-it-q4_K_M.txt
ollama create gemma4-31b-dense -f ./pc-rtx5090-32gb/gemma4-31b-it-q4_K_M.txt
ollama create qwen3.6-35b-moe -f ./pc-rtx5090-32gb/qwen3.6-35b-a3b-q4_K_M.txt
ollama create qwen3.8-27b-dense -f ./pc-rtx5090-32gb/qwen3.8-27b-q4_K_M.txt
ollama list
```

## Repository Structure
```
ollama-modelfiles/
├── README.md
├── mac-m3-24gb/
│   ├── gemma4-26b-mlx.txt
│   ├── gemma4-31b-mlx.txt
│   └── qwen3.8-27b-mlx.txt
├── pc-rtx5090-32gb/
│   ├── gemma4-26b-a4b-it-q4_K_M.txt
│   ├── gemma4-31b-it-q4_K_M.txt
│   ├── qwen3.6-35b-a3b-q4_K_M.txt
│   └── qwen3.8-27b-q4_K_M.txt
└── scripts/
    └── ollama-network-expose.ps1
```

## Parameters

| Parameter | Value | Description |
|-----------|-------|-------------|
| `num_ctx` | varies by model/hardware | Maximum context length in tokens |

Sampling settings (temperature, repeat penalty, ...) are deliberately not set in the Modelfiles — they stay with the base model or the client.

## VS Code Copilot Chat

After setup, select the desired model in Copilot Chat:
- `gemma4-26b-moe`
- `gemma4-31b-dense`
- `qwen3.6-35b-moe` *(PC only)*
- `qwen3.8-27b-dense`

## Scripts

| Script | Platform | Description |
|--------|----------|-------------|
| `scripts/ollama-network-expose.ps1` | Windows (PowerShell) | Exposes the Ollama API on the local network |

```powershell
# Run from repo root in an elevated PowerShell session
powershell -ExecutionPolicy Bypass -File .\scripts\ollama-network-expose.ps1
```