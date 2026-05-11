# 🟢 SECTION 10: FINE-TUNING, RLHF, AND ALIGNMENT

This file covers how models are adapted and aligned for safer, better assistant behavior.

---

## Q1. Walk through the RLHF process for LLM alignment.

### Answer:

RLHF means Reinforcement Learning from Human Feedback. It aligns model outputs with human preferences.

Typical process:
1. Pretrain the base model
2. Collect human preference data by ranking outputs
3. Train a reward model from those rankings
4. Optimize the LLM using reinforcement learning, often PPO-style methods

This helps the model become more helpful, safe, and instruction-following.


### Key Points:

- Human preference data
- Reward model
- Reinforcement learning optimization
- Improves helpfulness and safety

### Interview Tip:

Explain the human preference loop clearly. That is the interview signal.


### Follow-up Questions:

- Why is RLHF needed after pretraining?
- What is a reward model?
- What is the role of PPO in RLHF?

---

## Q2. What is the difference between fine-tuning and pretraining?

### Answer:

Pretraining teaches general language ability from massive data. Fine-tuning adapts that base model to a specific task, format, or domain.

The key interview distinction:
- Pretraining builds the foundation
- Fine-tuning shapes the behavior


### Key Points:

- Pretraining is broad
- Fine-tuning is targeted
- Fine-tuning is cheaper than training from scratch
- Used for task or domain adaptation

### Interview Tip:

Use examples like legal summarization, support bots, or code assistants.


### Follow-up Questions:

- When is fine-tuning better than RAG?
- What data do you need for fine-tuning?
- How do you evaluate a fine-tuned model?

---

## Q3. What are LoRA and QLoRA?

### Answer:

LoRA is a parameter-efficient fine-tuning method that trains low-rank adaptation matrices instead of updating all model weights. QLoRA combines quantization with LoRA to reduce memory usage even further.

These methods are popular because they make large-model adaptation much more affordable.


### Key Points:

- Parameter-efficient fine-tuning
- Lower memory usage
- Cheaper than full fine-tuning
- Good for large models

### Interview Tip:

Mention cost and GPU memory. Interviewers care about the engineering reason behind the method.


### Follow-up Questions:

- Why is parameter-efficient fine-tuning useful?
- What is the difference between LoRA and full fine-tuning?
- When would you use QLoRA?

---
