# Structured Output Fine-Tuning Project

## Overview

This project focuses on fine-tuning a language model to extract structured JSON data from unstructured business documents such as invoices and purchase orders.

The goal is to improve the **parse success rate** and ensure consistent machine-readable outputs for real-world data pipelines.

---

## Project Workflow

1. Schema Design
   Defined structured JSON schemas for invoices and purchase orders.

2. Data Curation
   Created a dataset of 80 examples with diverse formats and consistent schema.

3. Baseline Evaluation
   Evaluated base model performance on 20 test documents.

4. Fine-Tuning
   Trained the model using supervised fine-tuning (SFT).

5. Post Evaluation
   Compared performance before and after fine-tuning.

6. Failure Analysis
   Analyzed common failure cases and proposed improvements.

---

## Results

- Parse Success Rate improved from **20% → 75%**
- Key Accuracy improved significantly (**76% → 97.5%**)
- Output value consistency improved (Value Accuracy up to **93.8%**)

---

## Key Learnings

- Fine-tuning improves structured output reliability and format enforcement.
- Prompt engineering alone cannot guarantee value-level type casting and ISO transformations.
- Data quality and schema constraint training are more important than data quantity.

---

## Limitations

- Small dataset limits model coverage of exotic layouts.
- Lightweight model (Llama-3.2-3B-Instruct) can still leak formatting (like markdown code fences) on edge cases.

---

## Conclusion

Fine-tuning is the preferred approach for production structured data extraction where machine-readability is a hard constraint.

---

## Folder Structure

- schema/ → JSON schema definitions
- data/ → curated dataset and logs
- eval/ → evaluation results and comparison
- prompts/ → prompt experiments
- screenshots/ → training visuals
- report.md → final analysis
