# Final Report

## Prompting vs Fine-Tuning

Prompt engineering improves output format to some extent by guiding the model with explicit instructions. However, it is not reliable for production use because the model may still generate inconsistent responses such as markdown formatting, explanations, or missing keys.

Fine-tuning, on the other hand, modifies the model’s internal behavior by learning from structured input-output examples. This makes JSON formatting more consistent and predictable. In this project, fine-tuning improved parse success rate from 33% to 75%, demonstrating a significant improvement in reliability.

Prompt engineering is useful for quick experiments and small-scale tasks. Fine-tuning is more suitable for production systems where consistency and automation are critical.

## Conclusion

Fine-tuning is the preferred approach for structured data extraction tasks where machine-readable output is required. Prompting alone is insufficient for ensuring consistent JSON outputs.
