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
| qwen3.8:27b | Dense | `27b-mlx` | `27b-q4_K_M` | ~18 GB | 8192 | 131072 |


## Setup

### Mac Setup
```bash
# Create custom configs
ollama create gemma4-26b-coding -f ./mac-m3-24gb/gemma4-26b-mlx.txt
ollama create gemma4-31b-planning -f ./mac-m3-24gb/gemma4-31b-mlx.txt
ollama create qwen3.8-27b-planning -f ./mac-m3-24gb/qwen3.8-27b-mlx.txt
ollama list
```

### PC Setup
```bash
# Create custom configs
ollama create gemma4-26b-coding -f ./pc-rtx5090-32gb/gemma4-26b-a4b-it-q4_K_M.txt
ollama create gemma4-31b-planning -f ./pc-rtx5090-32gb/gemma4-31b-it-q4_K_M.txt
ollama create qwen3.6-35b-coding -f ./pc-rtx5090-32gb/qwen3.6-35b-a3b-q4_K_M.txt
ollama create qwen3.8-27b-planning -f ./pc-rtx5090-32gb/qwen3.8-27b-q4_K_M.txt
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
| `temperature` | 0.2 (coding) / 0.5 (planning) | Coding = deterministic output; Planning = more creative reasoning |
| `repeat_penalty` | 1.1 | Prevents repetitive outputs |

## VS Code Copilot Chat

After setup, select the desired model in Copilot Chat:
- `gemma4-26b-coding`
- `gemma4-31b-planning`
- `qwen3.6-35b-coding` *(PC only)*
- `qwen3.8-27b-planning`

## Scripts

| Script | Platform | Description |
|--------|----------|-------------|
| `scripts/ollama-network-expose.ps1` | Windows (PowerShell) | Exposes the Ollama API on the local network |

```powershell
# Run from repo root in an elevated PowerShell session
powershell -ExecutionPolicy Bypass -File .\scripts\ollama-network-expose.ps1
```