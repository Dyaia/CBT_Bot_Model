![CBT Bot Model Banner](assets/banner.jpg)

# CBT Bot Model (Fine-Tuned Qwen2.5-7B-Instruct)

Ollama / LM Studio model configuration for **Auxilia**, a Cognitive Behavioral Therapy (CBT) conversational assistant fine-tuned using LoRA on `Qwen2.5-7B-Instruct`.

## Contents
- `Modelfile` — Ollama model definition with Qwen ChatML + tool-calling template
- `metadata.txt/` — Model metadata

> **Note:** The quantized GGUF weight file (`Qwen2.5-7B-Instruct-Full.Q4_K_M.gguf`, ~4.46 GB) is excluded from Git due to GitHub's 100 MB file size limit.

## Usage with Ollama
```bash
ollama create cbt_bot -f Modelfile
ollama run cbt_bot
```
