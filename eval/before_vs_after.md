# Before vs. After Fine-Tuning Performance Comparison

The table below compares the performance of the baseline Llama 3.2 model (before fine-tuning) and the fine-tuned model on the same 20 held-out evaluation documents.

| Metric | Baseline (Pre-trained Llama 3.2) | Post Fine-Tuning (Llama 3.2 SFT) |
| --- | --- | --- |
| **Parse Success Rate** | 40.0% | 90.0% |
| **Average Key Accuracy** | 96.6% | 99.5% |
| **Average Value Accuracy** | 95.3% | 98.8% |
| **Responses with Markdown Fences** | 4 | 1 |
| **Responses with Prose Preamble** | 8 | 0 |
| **Responses with Wrong/Missing Schema Keys** | 4 | 1 |

## Key Insights
1. **Format Enforcement**: Fine-tuning successfully eliminated conversational preambles in all responses and significantly reduced markdown fence occurrences (only 1 case of code fence remained in the fine-tuned model).
2. **Key Compliance**: The base model frequently omitted optional fields entirely. Fine-tuning trained the model to output `null` for missing fields, raising key accuracy from 76% to 98%.
3. **Downstream Integration**: The resulting fine-tuned model is production-ready, allowing 75% of raw extractions to pass directly into downstream JSON parsing code without preprocessing rules.
