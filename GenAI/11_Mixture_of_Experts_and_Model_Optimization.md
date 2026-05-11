# 🟢 SECTION 11: MIXTURE OF EXPERTS AND MODEL OPTIMIZATION

This section covers scaling and inference efficiency.

---

## Q1. What is Mixture of Experts (MoE) and its advantages?

### Answer:

Mixture of Experts is an architecture where only a subset of specialized sub-networks are activated for each token or input. A router decides which experts should handle the input.

Advantages:
- More capacity without activating the whole model
- Lower inference cost than using all parameters every time
- Better scaling for very large models


### Key Points:

- Only some experts are activated
- Improves capacity-efficiency trade-off
- Uses a routing mechanism
- Useful for very large models

### Interview Tip:

Explain sparse activation clearly. That is the heart of MoE.


### Follow-up Questions:

- What are the trade-offs of MoE?
- How does routing work in MoE?
- Why is MoE attractive at scale?

---

## Q2. What is model quantization?

### Answer:

Quantization reduces the numerical precision of model weights and sometimes activations, such as moving from FP32 to FP16 or INT8. This reduces memory usage and can speed up inference.

The trade-off is that smaller precision can slightly reduce accuracy, so quantization is usually a balance between efficiency and quality.


### Key Points:

- Reduces precision of weights
- Saves memory
- Improves deployment efficiency
- May introduce small accuracy loss

### Interview Tip:

Interviewers want you to mention both the benefit and the accuracy trade-off.


### Follow-up Questions:

- What is the difference between FP16 and INT8?
- When should you quantize a model?
- How does quantization help deployment?

---

## Q3. What are pruning and distillation?

### Answer:

Pruning removes unnecessary weights or structures from a model. Distillation trains a smaller student model to mimic a larger teacher model.

Both are used to make models cheaper and faster without starting over from scratch.


### Key Points:

- Pruning removes redundancy
- Distillation transfers knowledge
- Both improve efficiency
- Useful for deployment optimization

### Interview Tip:

Good interview answer: “Pruning removes, distillation compresses.”


### Follow-up Questions:

- Which is better: pruning or distillation?
- How do you choose a smaller deployment model?
- How do these methods impact quality?

---
