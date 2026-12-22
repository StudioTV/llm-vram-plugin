---
name: local-llm-fit
description: Checks whether an open-weight LLM (Llama, Qwen, Gemma, Mistral, DeepSeek, GLM, gpt-oss, any Hugging Face or GGUF model) runs on a given GPU, Mac or PC, with how much VRAM, at what speed and in which quantization. Use when the user asks "can I run this model", "how much VRAM do I need", "which model for my GPU or Mac", "which quant", "how many GPUs", "will this fine-tune fit", or before writing an ollama, llama.cpp, vLLM, SGLang or MLX launch command, a Dockerfile or a deployment that serves an open model.
license: MIT
compatibility: Needs network access to studiotvai.com. Works with or without the studiotv-vram MCP server.
metadata:
  author: StudioTV
  version: "1.0.0"
---

# Will this LLM run on this machine?

Do not estimate memory from the parameter count alone: the KV cache depends on the architecture (sliding window, MLA, linear attention), and only some quantized files exist for each model. Look the numbers up.

## 1. Know the machine

Use what the user said. If they mean this computer and did not give the hardware, read it, and say what you found:

- NVIDIA: `nvidia-smi --query-gpu=name,memory.total --format=csv,noheader`
- Mac: `sysctl -n machdep.cpu.brand_string hw.memsize`
- Linux RAM: `grep MemTotal /proc/meminfo`
- Windows: `Get-CimInstance Win32_VideoController | Select-Object Name` and `(Get-CimInstance Win32_ComputerSystem).TotalPhysicalMemory`

Never ask for or send anything else about the machine. A name and a size of memory are enough.

## 2. Ask the calculator

With the `studiotv-vram` MCP server:

| Question | Tool | Arguments that matter |
| --- | --- | --- |
| Does model X run on my machine? | `estimate_vram` | `model`, `gpu`, `gpu_count` when there are several cards, `system_ram_gb` for a PC, `context` |
| How much memory does X need? | `estimate_vram` | `model` alone: one line per published file, with the smallest single GPU that holds it |
| How many GPUs for X? | `estimate_vram` | `model`, `gpu`, `gpu_count: "auto"` |
| Which models run here? | `models_that_fit` | `gpu`, `gpu_count`, `context` (64000 or more for a coding agent) |
| Will this fine-tune fit? | `estimate_training` | `model`, `gpu`, `method`, `trained_with` |
| What does the GPU cost to rent? | `gpu_prices` | `gpu` |

Without the MCP server, read the static files:

- `https://studiotvai.com/api/models/{id}.json`: weights by format, KV cache by context, GPUs needed, published GGUF sizes. Dots in the id become dashes: `qwen3.8-27b` is `qwen3-8-27b.json`
- `https://studiotvai.com/api/models.json`: every model, to find an id (80 KB: search it, do not read it whole)
- `https://studiotvai.com/api/gpus.json`: every GPU, Mac and machine

What the question left out is assumed (one machine, 32 GB of RAM in a PC, a starting context) and listed in the answer: repeat those assumptions, or ask.

If the tools and the files do not know the model, say so. Do not fill the gap with a guess.

## 3. Answer

1. Start with the verdict for the machine the user has: yes, yes with part of the model in system RAM, or no.
2. Give the quantization, the memory needed against the memory available, and the speed. Speeds are estimates: write "about".
3. On a no, give what would work: the answer lists it (another file, a shorter context, more cards, a bigger one, a smaller model).
4. Do not present a setup with several cards as a yes to someone who has one.
5. Give the `calculator_url` of the answer, so the user can change the setup.

## Writing a launch command

Set the context explicitly (`-c`, `OLLAMA_CONTEXT_LENGTH`, `--max-model-len`): the default of the engine is rarely what was sized. Use a file that is published for that model, and the flag the answer gives for system RAM (`-ngl` or `--n-cpu-moe`).
