# Will this LLM run on your machine?

This plugin gives your assistant the numbers of the [StudioTV LLM VRAM Calculator](https://studiotvai.com/llm-vram-calculator): whether an open-weight model fits on a GPU, a Mac or a PC, in which published file, at what speed and with which command, which model to pick for a machine, how many GPUs a bigger one needs, and what those GPUs cost to rent.

It contains one skill, `local-llm-fit`, and the address of one remote MCP server, `https://studiotvai.com/api/mcp`. The server is read-only, free, and needs no key and no account.

## Install

Claude Code, in a session (the repository name is the one this folder is published under):

```
/plugin install studiotv-llm-vram --marketplace StudioTV/llm-vram-plugin
```

Other agents that read skills: `npx skills add StudioTV/llm-vram-plugin`. The MCP server alone: `claude mcp add --transport http studiotv-vram https://studiotvai.com/api/mcp`, or `codex mcp add studiotv-vram --url https://studiotvai.com/api/mcp`.

## Try it

- Can Qwen3.8 27B run on one RTX 4090 with a 32K context?
- Which coding model should I run on a 24 GB Mac?
- Give me the Ollama command for gemma4:26b on an RTX 5060 Ti 16GB with 32 GB of RAM.
- How many H200s do I need to serve DeepSeek V4.1 Flash to 50 users?
- Will a QLoRA of Llama 3.1 8B fit on a 12 GB RTX 3060?

## If it does not answer

- The tools are missing: run `/mcp` in Claude Code and check that `studiotv-vram` is connected. It needs access to studiotvai.com and no key.
- "Unknown model": give the Hugging Face name, such as `Qwen/Qwen3.8-27B`, or the Ollama tag.
- The answer is about another machine: name the card with its memory ("RTX 5060 Ti 16GB"), how many you have, and the RAM of the PC.

## What leaves your computer

The model name, the GPU name, the amount of memory and the settings of your question go to studiotvai.com. When you ask about your own computer, the skill reads the GPU name and the memory with `nvidia-smi`, `sysctl` or their Windows equivalents. Nothing is installed. The server keeps daily counts per tool and per client name; it does not store IP addresses or what was asked. [Privacy](https://studiotvai.com/llm-vram-accuracy#privacy).

## How good are the numbers?

They are estimates. Every published benchmark we found is compared with them on [the accuracy page](https://studiotvai.com/llm-vram-accuracy), misses included. Found a wrong one? [Open an issue](https://github.com/StudioTV/llm-vram-feedback/issues) or write to contact@studiotvai.com.

## Changes

- **1.1.0** (December 2026): the best model for a use (`use`), the launch command and the published file in the answer, Ollama tags and GGUF file names understood, versioned addresses for the static files.
- **1.0.0** (December 2026): first version.
