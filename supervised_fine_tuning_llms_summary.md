# Supervised Fine-Tuning of LLMs

**Course:** Advanced Programming for Data Science
**Instructor:** VANN Visal
**Source:** Supervised_Fine-tuning_LLMs-1.pdf (34 slides)

---

## 1. What to master

| Topic | Understand | Priority |
|---|---|---|
| Fine-tuning | Adapt a pretrained model to a new task | Very high |
| Model loader | Model-specific vs AutoModel loaders | Very high |
| Quantization | FP32 → INT8 / FP16, BitsAndBytesConfig | High |
| Data preparation | Raw → conversation format → chat template | Very high |
| PEFT / LoRA | Freeze weights, train small A and B matrices | Very high |
| Trainer setup | Configs + model + collator + datasets → train() | High |
| Training diagnosis | Loss vs val loss, overfitting vs underfitting | Very high |
| Checkpoints | Resume, evaluate, deploy | High |

---

## 2. Fine-tuning

Fine-tuning adapts a **pretrained model** to a new, specific task by continuing training on a smaller, task-specific dataset. It reuses knowledge learned from large-scale data and adjusts parameters to improve performance on the new task.

```text
Pretrained model → Small task dataset → Task-specific model
```

---

## 3. Model & preprocessor setup

### Model loader

A model loader loads a pretrained model, its architecture, and its weights into memory, for inference or further training.

| Loader | When to use it | Example |
|---|---|---|
| Model-specific | You know the exact architecture | `BertForSequenceClassification` |
| AutoModel | Let the identifier pick the architecture | `AutoModelForCausalLM` |

```python
# Model-specific — tied to one architecture
BertForSequenceClassification.from_pretrained('bert-base-uncased')
GPT2LMHeadModel.from_pretrained('gpt2')
T5ForConditionalGeneration.from_pretrained('t5-small')

# AutoModel — architecture chosen from the identifier
AutoModelForSequenceClassification.from_pretrained('bert-base-uncased')
AutoModelForTokenClassification.from_pretrained('roberta-base')
AutoModelForCausalLM.from_pretrained('gpt2')
```

### Processor loader

`AutoProcessor` picks the right processor for the model type. It combines tokenizer, feature extractor, and image processor as needed.

| Processor type | For |
|---|---|
| Tokenizer | Text |
| Image processor | Images |
| Audio processor | Audio |
| Multimodal / audio-text | Combined inputs |

### Quantization

Quantization reduces the precision of weights or activations, so the model is smaller, faster, and more efficient. Weights are often FP32; quantization uses INT8 or FP16 instead.

```python
from transformers import BitsAndBytesConfig
import torch

bnb_config = BitsAndBytesConfig(
    load_in_8bit=True,               # load weights in 8-bit
    bnb_8bit_use_double_quant=True,  # extra quant layer
    bnb_8bit_quant_type="nf4",       # quant type, as in slides
    bnb_8bit_compute_dtype=torch.float16,  # compute dtype
)
```

When loading a model, use either a quantization config or the `load_in_4bit` hyperparameter.

---

## 4. Data preparation

Data must be structured to fit the tokenizer, model architecture, and training pipeline.

```text
Raw data → Conversation format → Chat template → Data collator → Trainer
```

| Stage | What happens |
|---|---|
| Raw formats | JSON, CSV, or text. Prefer key–value JSON, easy to load with `load_dataset` and to retrieve each feature. |
| Conversation format | Multi-turn dialogue as structured user / assistant messages, so the model learns the flow of interaction. |
| Chat template | `apply_chat_template()` turns conversations into one text string in the chat model's expected format. |
| Data collator | Prepares batches: tokenization, padding to equal length, masks / labels, and chat templates for some collators. |

How to identify the right format: check the Hugging Face model description, print the chat template, or check the training dataset.

You do not usually call the collator yourself — pass it to the trainer as an argument. Collators can come from `transformers` or `unsloth`, or be defined manually as a function.

---

## 5. Supervised trainer setup

### PEFT

**PEFT** (Parameter-Efficient Fine-Tuning) fine-tunes only a small subset of parameters instead of the whole model. Training is faster, uses less memory, and is more efficient — especially for large LLMs.

### LoRA

**LoRA** (Low-Rank Adaptation) freezes the original weights and adds small trainable low-rank matrices to transformer layers. The weight update is split into two small matrices, A and B, with rank *r* much smaller than the full model size.

**Slides example:** original weight W is 512 × 512. LoRA adds A (512 × 8) and B (8 × 512), with r = 8.

```text
W' = W + AB   # AB is (512 x 8) x (8 x 512) = 512 x 512
```

| | Parameters trained |
|---|---|
| Full fine-tuning | 262,144 (512 × 512) |
| LoRA, r = 8 | 8,192 (512 × 8 + 8 × 512) |
| Saving | **97% fewer trainable parameters** |

To identify target module names for LoRA, use `print(model)`.

### Trainer

Pass the configs, model, processor, data collator, training dataset, and evaluation dataset (optional) to the trainer, then call `trainer.train()` to start.

```python
trainer.train()  # starts fine-tuning
```

---

## 6. Training diagnosis

### Loss & validation loss

| Signal | Reading |
|---|---|
| Training loss falling | The model is learning. |
| Training loss extremely low | Possible overfitting — it memorized the data. |
| Val loss much higher than train loss | Overfitting — good on training data, poor on new data. |
| Both losses high | Underfitting — it has not learned enough. |

```text
Train loss ↓, val loss ↓ = learning
Train loss ↓, val loss ↑ = overfitting
Both high = underfitting
```

### Weights & Biases

**WandB** tracks, visualizes, and analyzes experiments. Set `report_to = "wandb"` in the trainer config and it logs training metrics to your WandB dashboard automatically. Initialize wandb before `trainer.train()` — it prompts for login on first use only.

---

## 7. Model checkpoints

A checkpoint is a saved state of a model at a point during training: weights, optimizer state, and metadata such as training step and loss.

| Use | Why |
|---|---|
| Resume | Continue training if interrupted. |
| Save progress | Avoid retraining from scratch. |
| Evaluate stages | Pick the best version. |
| Deploy | Use the trained model for inference. |

Load a checkpoint directly, or apply the checkpoint adapter on the base model it was trained on.

> **Exam trap:** LoRA does **not** update the original weights — they stay frozen. Only A and B are trained. And a checkpoint is more than weights: it also saves the optimizer state, so training can resume.

---

## 8. Quick self-test

1. What is fine-tuning, in one sentence?
2. When would you use a model-specific loader instead of AutoModel?
3. What does quantization change, and why do it?
4. What does `apply_chat_template()` do?
5. What does a data collator handle before a batch reaches the model?
6. LoRA, r = 8, W is 512 × 512 — how many parameters are trained, and what is saved?
7. Train loss is falling but val loss is rising. What is happening?
8. What does a checkpoint contain, beyond the model weights?

**Answers:** 1. Adapting a pretrained model to a new task by continuing training on a small task dataset. 2. When you know the exact architecture. 3. It lowers weight / activation precision (e.g. FP32 → INT8 / FP16) to make the model smaller, faster, more efficient. 4. It converts conversation-format data into a single text string in the chat model's expected format. 5. Tokenization, padding, masks / labels, and chat templates for some collators. 6. 8,192 parameters; 97% saved vs 262,144. 7. Overfitting. 8. Optimizer state and metadata such as training step and loss.

---

*Prepared from Supervised_Fine-tuning_LLMs-1.pdf (34 slides, VANN Visal). Only values printed in the slides are used here — no extra hyperparameters were invented.*
