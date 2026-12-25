# LoRA Research & Fine-Tuning Experiments

This project explores how Large Language Models (LLMs) can be efficiently fine-tuned using **LoRA (Low-Rank Adaptation)** and **Quantization**.

## Summary
As part of this research, experiments were conducted to run powerful models like `Qwen/Qwen2.5-3B-Instruct` quickly with low VRAM usage. It demonstrates how memory can be saved by updating only a small fraction of parameters instead of training the entire model.

## Key Highlights
- **Base Model:** Qwen/Qwen2.5-3B-Instruct
- **Technique:** QLoRA (4-bit Quantization + LoRA)
- **Frameworks:** Hugging Face Transformers, PEFT, BitsAndBytes
- **Environment:** Google Colab (T4 GPU)

## Benefits
1. **Cost-Effective:** Enables training on a standard T4 GPU without requiring expensive hardware.
2. **Faster Inference:** Improves response speed through quantization and optimized engines.
3. **Domain Adaptation:** Allows easy customization of the model for specific tasks.

## Notebook Structure
- **Baseline:** Analysis of model performance without LoRA.
- **LoRA Implementation:** Adding adapters using PEFT.
- **Quantization:** Memory optimization with 4-bit quantization.
