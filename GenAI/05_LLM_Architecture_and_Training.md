# 🟢 SECTION 5: LLM ARCHITECTURE AND TRAINING

This is where interviewers check whether you understand how an LLM is built and trained.

---

## Q1. What defines a large language model (LLM) and its training process?

### Answer:

An LLM is a very large transformer-based model trained on massive text corpora to predict and generate language. It usually learns the next token in a sequence during pretraining.

Typical training flow:
1. Tokenize the text
2. Train on next-token prediction
3. Fine-tune on instructions or domain data
4. Align with human feedback

The scale of data, parameters, and compute is what makes it “large.”


### Key Points:

- Transformer-based
- Trained on huge text datasets
- Usually predicts the next token
- Often refined with fine-tuning and alignment

### Interview Tip:

A good answer connects model size, data scale, and training stages.


### Follow-up Questions:

- What is pretraining vs fine-tuning?
- What is instruction tuning?
- How does RLHF fit into training?

---

## Q2. What is the difference between pre-training and fine-tuning?

### Answer:

Pre-training teaches the model general language and world patterns from massive unlabeled data. Fine-tuning adapts the already-trained model to a specific behavior, domain, or instruction-following style.

Interview summary:
- Pre-training = broad knowledge
- Fine-tuning = task adaptation

Fine-tuning is cheaper than training from scratch and much more practical for domain use cases.


### Key Points:

- Pre-training learns general language patterns
- Fine-tuning adapts to a specific use case
- Fine-tuning is cheaper than training from scratch
- Useful for domain or instruction behavior

### Interview Tip:

Explain not just the definition, but why companies fine-tune instead of retraining from zero.


### Follow-up Questions:

- When should you use fine-tuning instead of RAG?
- What is instruction tuning?
- What data is needed for fine-tuning?

---

## Q3. What is instruction tuning?

### Answer:

Instruction tuning is training a model on instruction-response examples so it learns to follow user commands more reliably. It helps the model move from a raw next-token predictor to a helpful assistant.

This is one of the biggest reasons modern chat models feel aligned with user intent.


### Key Points:

- Trains on instruction-response pairs
- Improves assistant-like behavior
- Makes outputs more useful and consistent
- Important step before or alongside RLHF

### Interview Tip:

Mention that instruction tuning improves usability, not just raw accuracy.


### Follow-up Questions:

- How is instruction tuning different from RLHF?
- Why is instruction tuning important for chat models?
- Can a model be useful without instruction tuning?

---

## Q4. Name major LLMs and categorize them as proprietary versus open source.

### Answer:

Proprietary models are closed models provided by companies through APIs. Open-source models publish weights or are openly available for self-hosting.

Examples usually discussed in interviews:
- Proprietary: GPT-family models, Claude, Gemini
- Open source: Llama, Mistral, Falcon, Qwen-style open models

The exact landscape changes over time, so in an interview the safest answer is to describe the category first and then give examples.


### Key Points:

- Two categories: proprietary and open source
- Proprietary models are API-first
- Open-source models can often be self-hosted
- Examples change over time

### Interview Tip:

Do not memorize only brand names. Explain the difference in access, deployment, and control.


### Follow-up Questions:

- What are the trade-offs between open and proprietary models?
- When should a company self-host an open model?
- Why do some teams prefer API models?

---
