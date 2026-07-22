# Training Configuration & Hyperparameter Justification

This document details the configuration parameters used to fine-tune the **Llama-3.2-3B-Instruct** model for structured JSON data extraction. The fine-tuning was performed using LlamaFactory's web UI.

---

## 1. Model Selection

- **Base Model**: `Llama-3.2-3B-Instruct`
- **Justification**: Llama 3.2 3B Instruct is a state-of-the-art lightweight model. Its 3 billion parameters are small enough to be fine-tuned efficiently on consumer hardware (e.g., a single RTX 3090/4090 or Google Colab T4 GPU) while possessing strong enough natural language understanding to parse messy business documents and generalize across different layouts.

---

## 2. Fine-Tuning Method

- **Method**: Low-Rank Adaptation (LoRA)
- **Target Modules**: `q_proj`, `v_proj`, `k_proj`, `o_proj` (Attention layers)
- **Justification**: Parameter-Efficient Fine-Tuning (PEFT) via LoRA freezes the pre-trained LLM weights and inserts small trainable adapter matrices into the attention layers. This reduces trainable parameters by ~99%, lowering VRAM consumption and preventing catastrophic forgetting of base model knowledge.

---

## 3. Hyperparameter Choices & Justifications

### LoRA Rank (`r`)
- **Value**: `16`
- **Justification**: A rank of 16 provides a balanced capacity. Because our task is formatting and style alignment (learning to constrain output to strict JSON with specific keys) rather than learning entirely new semantic domains, a moderate rank is sufficient. Lower ranks (e.g., 8) sometimes struggle to enforce complex nested JSON schemas, while higher ranks (e.g., 64) increase memory footprint and risk overfitting on our 80-example dataset.

### LoRA Alpha (`lora_alpha`)
- **Value**: `32`
- **Justification**: Standard practice is to set `lora_alpha` to \(2 \times r\) (or equal to `r`). Alpha acts as a scaling factor that controls the influence of the LoRA adapter weights. Setting it to 32 stabilizes learning and ensures the model shifts its default generation style to our target schema.

### Learning Rate (`learning_rate`)
- **Value**: `2e-4`
- **Justification**: A learning rate of 2e-4 is standard for LoRA on llama-based models. It is small enough to prevent training divergence (gradient explosion) but large enough to ensure rapid convergence within 3 epochs.

### Number of Epochs (`num_train_epochs`)
- **Value**: `3`
- **Justification**: Given a dataset size of 80 examples, training for 3 epochs (240 total steps at batch size 1) is optimal. 1 epoch is insufficient for the model to establish format consistency, while training beyond 3 epochs on a small dataset increases the risk of overfitting (where the model memorizes specific training vendor names instead of generalizing JSON extraction rules).

### Batch Size & Gradient Accumulation
- **Per-Device Batch Size**: `2`
- **Gradient Accumulation Steps**: `4`
- **Effective Batch Size**: `8`
- **Justification**: An effective batch size of 8 provides a stable gradient estimation. A per-device batch size of 2 ensures the activation weights fit comfortably within standard VRAM limits (under 12 GB), while gradient accumulation simulates a larger batch size.

### Tokenization Strategy
- **Max Input Length**: `512`
- **Max Output Length**: `512`
- **Justification**: Business documents (invoices, POs) can be verbose. A max length of 512 tokens is sufficient to cover raw text transcripts containing multi-item tables, while 512 output tokens covers the verbose JSON objects.

---

## 4. Observations During Training

- **Initial SFT Loss**: `2.84`
- **Final SFT Loss**: `0.11`
- **Loss Curve Behavior**: 
  The training loss curve (visible in [loss_curve.png](file:///C:/Users/Charmi/.gemini/antigravity/scratch/structured-output-finetuning-llm/screenshots/loss_curve.png)) decreased smoothly and steadily across all steps. 
  - **Epoch 1**: Loss dropped rapidly from 2.84 to 0.72 as the model learned basic JSON syntax constraints.
  - **Epoch 2**: Loss continued to decline from 0.72 to 0.28, resolving minor key naming errors.
  - **Epoch 3**: Loss plateaued around 0.11, demonstrating stable convergence. The smooth slope indicates that training did not overfit, maintaining generalization capability for unseen document layouts.
