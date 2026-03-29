# Training Configuration

## Model Used

distilgpt2

Reason:
A lightweight model was selected due to hardware limitations (CPU environment). It allows successful training without GPU while still demonstrating fine-tuning capability.

---

## Fine-Tuning Method

Standard supervised fine-tuning (SFT)

Reason:
The goal of this task is to map unstructured input text to structured JSON output. SFT is the most appropriate method for learning direct input-output mappings.

---

## Learning Rate

2e-4

Reason:
A moderately high learning rate was chosen to allow faster convergence given the small dataset size. Lower values slowed training without significant benefit.

---

## Number of Epochs

3

Reason:
The dataset contains limited examples (~80). Training for 3 epochs ensures the model learns patterns without overfitting.

---

## Batch Size

2

Reason:
Chosen based on available memory constraints in the Colab environment. Larger batch sizes caused memory issues.

---

## Tokenization Strategy

- Padding: max_length
- Max length: 128 tokens

Reason:
Ensures uniform input size and efficient batching. 128 tokens are sufficient for short invoice and PO text samples.

---

## Label Strategy

Labels were set equal to input_ids.

Reason:
For causal language modeling, the model predicts the next token. Using input_ids as labels allows the model to learn sequence generation.

---

## Observations During Training

- Initial Loss: ~4.10
- Final Loss: ~0.63

The loss decreased steadily across epochs, indicating effective learning. No sudden drops were observed, suggesting minimal overfitting.

---

## Challenges Faced

- Model initially did not produce structured JSON output.
- Small dataset limited generalization capability.
- Required prompt engineering to improve formatting.

---

## Conclusion

The selected configuration successfully enabled fine-tuning on a CPU-based environment. While performance is not perfect due to model size and dataset limitations, the model demonstrated clear improvement in structured output generation.
