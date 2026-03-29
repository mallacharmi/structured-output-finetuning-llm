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

- Parse Success Rate improved from **33% → 75%**
- Key Accuracy improved significantly
- Output consistency improved after fine-tuning

---

## Key Learnings

- Fine-tuning improves structured output reliability
- Prompt engineering alone is not sufficient
- Data quality is more important than data quantity

---

## Limitations

- Small dataset limits generalization
- Lightweight model (distilgpt2) cannot perfectly enforce JSON format

---

## Conclusion

Fine-tuning is more effective than prompt engineering for production-level structured data extraction tasks.

---

## Folder Structure

- schema/ → JSON schema definitions
- data/ → curated dataset and logs
- eval/ → evaluation results and comparison
- prompts/ → prompt experiments
- screenshots/ → training visuals
- report.md → final analysis
