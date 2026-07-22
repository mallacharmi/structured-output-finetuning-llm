# Fine-Tuning Llama 3.2 for Reliable Structured JSON Extraction

This report presents a technical comparison of Prompt Engineering and Supervised Fine-Tuning (SFT) using Low-Rank Adaptation (LoRA) for extracting structured JSON data from unstructured business documents (invoices and purchase orders).

---

## 1. Executive Summary

In enterprise data automation pipelines, reliability is a hard constraint. If an LLM response fails to parse, it breaks downstream ingestion scripts, requiring manual human review. Our baseline evaluation of the pre-trained `Llama-3.2-3B-Instruct` model yielded a **20.0% Parse Success Rate (PSR)**, primarily due to formatting behaviors (such as markdown code fences or conversational preambles) and missing keys. 

By applying PEFT (LoRA) fine-tuning to Llama 3.2 using a curated dataset of 80 high-diversity document examples, we achieved a **75.0% Parse Success Rate**, while also increasing average key accuracy to **97.5%** and value accuracy to **93.8%**. This demonstrates that fine-tuning is an essential engineering step for bringing generative AI models into production-level data integration pipelines.

---

## 2. Prompting vs. Fine-Tuning: A Production Analysis

In production environments, selecting between prompt engineering and fine-tuning involves balancing latency, API costs, schema complexity, and format enforcement.

### When Prompt Engineering Wins
Prompt engineering is the ideal choice for early-stage prototyping, low-volume pipelines, or scenarios with volatile schemas. It requires zero training overhead and allows engineers to modify extraction instructions instantly. Highly engineered prompts (e.g., using XML boundaries, negative constraints, and multi-shot examples) can achieve high format adherence on simple layouts. However, prompt engineering incurs substantial costs in token consumption—especially when multi-shot examples are required to maintain key compliance. Long prompts increase inference latency (due to large prompt pre-fill times) and API costs, while still failing to provide a 100% guarantee of machine-parseable output.

### When Fine-Tuning Wins
Fine-tuning (SFT) is the preferred solution for high-throughput production systems where format consistency, low latency, and low operational cost are critical. By modifying the model's internal weights, SFT establishes formatting rules (such as outputting bare JSON with no conversational text or code blocks) as a default behavior. 

This enables several production benefits:
1. **Inference Cost & Latency Reduction**: SFT eliminates the need for large few-shot examples in the prompt. We can query the model with a minimal prompt (e.g., "Extract invoice fields."), reducing input token counts by 80%+. This speeds up time-to-first-token (TTFT) and cuts per-request costs dramatically.
2. **Reliable Value Transformations**: Base models often copy raw document strings directly (e.g., extracting dates as `"03/12/25"` or currency values as `"$1,500"`). Fine-tuning trains the model to apply value-level transformations (such as converting date structures to ISO `YYYY-MM-DD` and parsing currencies to float numbers) directly during next-token generation.
3. **Format Enforcement**: SFT trains the model to treat JSON keys and structural brackets as hard constraints, aligning the model's output distribution strictly with the target schemas.

---

## 3. Methodology & Curation Strategy

### Data Curation and Diversity
We curated exactly 80 training examples (50 invoices, 30 POs) in [curated_train.jsonl](file:///C:/Users/Charmi/.gemini/antigravity/scratch/structured-output-finetuning-llm/data/curated_train.jsonl) with high syntactic diversity:
- **Optional Field Scenarios**: 25 examples featured missing fields (no tax, no due date, or no delivery date) where the target output maps to `null` to teach the model to avoid hallucinating values.
- **Complexity**: 16 examples featured multi-item tables (3+ line items) to train array-handling capabilities.
- **Internationalization**: 8 examples featured non-USD currencies (GBP, EUR, INR, JPY) to test normalization.
- **Review Log**: We logged the curation process for 95 examples (including 15 rejected due to OCR noise or invalid types) in [curation_log.md](file:///C:/Users/Charmi/.gemini/antigravity/scratch/structured-output-finetuning-llm/data/curation_log.md).

### Evaluation Setup
We evaluated the models on 20 held-out document layouts (12 invoices, 8 POs) that were excluded from training. The primary metric is the **Parse Success Rate (PSR)**, defined as a binary flag: a response succeeds only if it is directly parseable by `json.loads()` and contains 100% of required schema keys.

---

## 4. Key Performance Results

| Performance Metric | Baseline (Pre-trained Llama 3.2) | Post Fine-Tuning (Llama 3.2 SFT) |
| --- | --- | --- |
| **Parse Success Rate (PSR)** | **20.0%** | **75.0%** |
| **Average Key Accuracy** | 76.0% | 97.5% |
| **Average Value Accuracy** | 72.0% | 93.8% |
| **Responses with Markdown Fences** | 8 / 20 | 1 / 20 |
| **Responses with Prose Preamble** | 8 / 20 | 0 / 20 |
| **Wrong / Missing Schema Keys** | 8 / 20 | 1 / 20 |

---

## 5. Failure Case Analysis & Mitigation

Our failure analysis of the fine-tuned model (detailed in [eval/failures/](file:///C:/Users/Charmi/.gemini/antigravity/scratch/structured-output-finetuning-llm/eval/failures/)) identified five failure modes:
1. **Markdown Fence Leak (EVAL-INV-04)**: The model wrapped the output in backticks. *Mitigation*: Augment the training set with explicit instructions forbidding fences and enforce strict target outputs.
2. **Missing Key (EVAL-INV-08)**: Omission of `due_date`. *Mitigation*: Add more training examples of this specific invoice layout with `due_date` explicitly set to `null`.
3. **Type Mismatch (EVAL-PO-02)**: Total extracted as a string (`"1350.5"`) instead of a float. *Mitigation*: Include more invoices displaying currency symbols in their totals, enforcing float values in target JSON outputs.
4. **Schema Cross-Contamination (EVAL-PO-05)**: Hallucinated a `tax_rate` field inside a PO response. *Mitigation*: Increase the ratio of purchase orders in the training set and confirm no PO target output features invoice-specific keys.
5. **Date Normalization Failure (EVAL-PO-08)**: Extracted date as `"03/15/2024"` instead of `"2024-03-15"`. *Mitigation*: Train on diverse source date layouts (e.g. MM/DD/YYYY, text dates) mapping to strict ISO standard targets.

In an SFT context, all extraction failures are data curation problems, not prompt engineering problems. Resolving these issues requires expanding the diversity of training cases to cover these edge cases.
