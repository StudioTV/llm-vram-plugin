---
name: local-llm-fit
description: Checks whether an open-weight LLM (Llama, Qwen, Gemma, Mistral, DeepSeek, GLM, gpt-oss, any Hugging Face or GGUF model) runs on a given GPU, Mac or PC, with how much VRAM, at what speed and in which quantization. Use when the user asks "can I run this model", "how much VRAM do I need", "which model for my GPU or Mac", "which quant", "how many GPUs", "will this fine-tune fit", or before writing an ollama, llama.cpp, vLLM, SGLang or MLX launch command, a Dockerfile or a deployment that serves an open model.
license: MIT
compatibility: Needs network access to studiotvai.com. Works with or without the studiotv-vram MCP server.
metadata:
  author: StudioTV
  version: "1.1.0"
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
| How much memory does X need? | `estimate_vram` | `model` alone: one line per published file, with the smallest common card that holds it |
| How many GPUs for X? | `estimate_vram` | `model`, `gpu`, `gpu_count: "auto"`, `concurrent_requests` for several users at once |
| Which command starts it? | `estimate_vram` | the same question with `engine` (`ollama`, `lmstudio`, `llamacpp`, `mlx`, `vllm`, `sglang`): read `run_command` |
| Which model should I run here? | `models_that_fit` | `gpu`, `system_ram_gb` for a PC, `use` (`chat`, `code`, `images` or `agents`), `context` (64000 or more for a coding agent) |
| Which models run here, by another order? | `models_that_fit` | `sort` (`size`, `newest`, `speed`), `limit` (10 by default, 50 at most), `min_tokens_per_second` |
| Will this fine-tune fit? | `estimate_training` | `model`, `gpu`, `method`, `trained_with`, `system_ram_gb` for graphics built into the processor |
| What does the GPU cost to rent? | `gpu_prices` | `gpu` |

`model` takes the name the user gave: a Hugging Face id or link, an Ollama tag (`gemma4:26b`), a GGUF file name, a name with its quantization ("Qwen3.8 27B Q4_K_M"), or one file of a GGUF repository (`bartowski/Qwen3.8-27B-GGUF:Q4_K_M`). `gpu` takes the name of a card with its memory ("RTX 5060 Ti 16GB"), or the line `nvidia-smi` gives. When a name fits several models or cards, the tool lists them: pick the one the user means, or ask.

`models_that_fit` needs `gpu`: ask for the machine rather than guess it. It ranks by published score (LMArena, or Epoch AI where LMArena has no votes). When it says that no model has a published score for that use, it gives the newest first: that is not a recommendation. With `use: "images"`, every line is counted with one image.

Without the MCP server, read the static files:

- `https://studiotvai.com/api/v1/models/{id}.json`: weights by format, KV cache by context, GPUs needed, published GGUF sizes. Dots in the id become dashes: `qwen3.8-27b` is `qwen3-8-27b.json`
- `https://studiotvai.com/api/v1/models.json`: every model, to find an id (80 KB: search it, do not read it whole)
- `https://studiotvai.com/api/v1/gpus.json`: every GPU, Mac and machine

What the question left out is assumed and listed in the answer: repeat those assumptions, or ask. `estimate_vram` counts one machine, 32 GB of RAM in a PC and a starting context. `models_that_fit` assumes no RAM: without `system_ram_gb`, it lists only what fits entirely in GPU memory.

If the tools and the files do not know the model, say so. Do not fill the gap with a guess.

## 3. Answer

1. Start with the verdict for the machine the user has: yes, yes with part of the model in system RAM, or no. The `summary` field says it in one to three sentences.
2. Give the quantization and the published `file`, the memory needed against the memory available, and the speed. Speeds are estimates: write "about".
3. On a no, give what would work: the answer lists it (another file, a shorter context, more cards, a bigger one, a smaller model).
4. Do not present a setup with several cards as a yes to someone who has one.
5. Give the `calculator_url` of the answer, so the user can change the setup, and cite `model_page` when you quote its numbers.

## Writing a launch command

When the answer has a `run_command`, use it as it is: it loads the file that was counted, at the context that was counted. `run_with` names the engine, which must already be installed: check, and say how to install it when it is missing. The lines that start with `#` say what to know before running it. Show the command to the user before you run it: it downloads the whole model.

When it has none (a cluster, a model no engine runs yet, a repository from an unknown account), the setup needs a decision from the user. If you write a command yourself, set the context explicitly (`-c`, `OLLAMA_CONTEXT_LENGTH`, `--max-model-len`), since the default of the engine is rarely what was sized, and use a file that is published for that model.
