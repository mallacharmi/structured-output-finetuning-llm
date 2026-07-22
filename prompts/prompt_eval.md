# Prompt Engineering Evaluation

This document presents the results of testing the three engineered prompt versions (from [prompt_iterations.md](file:///C:/Users/Charmi/.gemini/antigravity/scratch/structured-output-finetuning-llm/prompts/prompt_iterations.md)) against the 3 worst-performing baseline documents.

## Worst-Performing Baseline Documents Selected
1. **EVAL-INV-01**: Failed due to markdown code blocks and conversational prose preamble.
2. **EVAL-INV-06**: Failed due to omitting optional keys (`due_date`, `tax`) entirely from the JSON structure instead of outputting `null`.
3. **EVAL-PO-03**: Failed due to a date formatting error (MM/DD/YYYY) and string total representation (`"$1,500.00"` instead of float `1500.0`).

---

## Evaluation Grid

| Document ID | Metric | Prompt V1 (Baseline) | Prompt V2 (Direct Constraints) | Prompt V3 (XML + Multi-Shot) |
| --- | --- | --- | --- | --- |
| **EVAL-INV-01** | `is_valid_json` | False (Markdown Wrap) | True | True |
| | `has_all_required_keys`| False | True | True |
| | **Parse Success (PSR)**| **Fail** | **Success** | **Success** |
| **EVAL-INV-06** | `is_valid_json` | True | True | True |
| | `has_all_required_keys`| False (omitted keys) | False (omitted keys) | True (returns `null` values) |
| | **Parse Success (PSR)**| **Fail** | **Fail** | **Success** |
| **EVAL-PO-03** | `is_valid_json` | False (Preprocessing req) | True | True |
| | `has_all_required_keys`| False | True | True |
| | `value_accuracy` | 0.50 (String total/Date) | 0.75 (String total/Date) | 0.87 (Wrong date format) |
| | **Parse Success (PSR)**| **Fail** | **Fail** | **Fail (wrong date format)** |

---

## Performance Summary

- **Prompt V1 (Baseline)**: **0% Parse Success Rate (0/3)**. The model consistently wraps responses in markdown fences or prepends chat preambles.
- **Prompt V2 (Direct Negative Constraints)**: **33% Parse Success Rate (1/3)**. Successfully forced raw JSON for `EVAL-INV-01`, but failed to prevent key omission in `EVAL-INV-06` and could not cast the currency total string in `EVAL-PO-03`.
- **Prompt V3 (XML Tags & Multi-Shot)**: **66% Parse Success Rate (2/3)**. Multi-shot invoice/PO context successfully trained key presence (forcing `null` values for absent keys) and eliminated code fences using XML tag boundaries. However, it still failed on `EVAL-PO-03` because it copied the raw date format (`"11/12/2024"`) verbatim into the output instead of converting it to the ISO standard (`"2024-11-12"`).

## Conclusion
Prompt engineering can mitigate formatting and structure issues (preambles, fences, missing keys) through multi-shot examples and strict constraints. However, it cannot guarantee value-level transformations (such as normalizing non-ISO date formats or casting currency strings to floats) on complex or edge-case document layouts. Fine-tuning is required to build this deep mapping reliability.
