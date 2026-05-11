# 🟢 SECTION 6: PROMPT ENGINEERING AND IN-CONTEXT LEARNING

This section helps you show practical prompting skills, which interviewers love for applied GenAI roles.

---

## Q1. What is prompt engineering?

### Answer:

Prompt engineering is the practice of designing inputs that guide an LLM toward better outputs. It includes role setting, formatting, constraints, examples, and step-by-step instructions.

A strong answer should mention that prompt engineering is not magic. It is about reducing ambiguity so the model has less room to guess.


### Key Points:

- Designing inputs to guide the model
- Can improve reliability and style
- Includes constraints and examples
- Reduces ambiguity

### Interview Tip:

Mention that prompts are a control surface, not just text.


### Follow-up Questions:

- What is few-shot prompting?
- What is system prompting?
- How does prompt engineering reduce hallucination?

---

## Q2. What is in-context learning?

### Answer:

In-context learning is when an LLM learns a task from examples inside the prompt without changing its weights. The model infers the pattern from the provided context and applies it immediately.

This is why you can give a few examples in the prompt and get the model to imitate the same pattern.


### Key Points:

- Learning happens inside the prompt
- No weight updates required
- Works through pattern recognition
- Useful for fast task adaptation

### Interview Tip:

A recruiter wants you to distinguish in-context learning from fine-tuning.


### Follow-up Questions:

- How is in-context learning different from fine-tuning?
- Why does few-shot prompting work?
- What are the limits of in-context learning?

---

## Q3. What are temperature, top-k, and top-p?

### Answer:

These are sampling controls used to shape the randomness of model output.

- Temperature changes how sharp or flat the probability distribution is.
- Top-k limits the model to the k most likely tokens.
- Top-p keeps only tokens whose cumulative probability reaches p.

Lower values make output safer and more deterministic. Higher values make output more creative and varied.


### Key Points:

- Control randomness in generation
- Lower values increase determinism
- Higher values increase creativity
- Useful for tuning chatbot behavior

### Interview Tip:

Interviewers appreciate candidates who can explain both the mechanism and the trade-off.


### Follow-up Questions:

- Which setting is best for code generation?
- Which setting is best for creative writing?
- How do these parameters affect hallucination?

---

## Q4. What is chain-of-thought prompting?

### Answer:

Chain-of-thought prompting asks the model to reason through a problem step by step before giving a final answer. It often improves performance on arithmetic, logic, and multi-step reasoning.

In interviews, mention both the benefit and the caution:
- Better reasoning
- Sometimes longer outputs
- Not always appropriate for production exposure of internal reasoning


### Key Points:

- Encourages step-by-step reasoning
- Improves multi-step tasks
- Can produce better answers
- Should be used thoughtfully in production

### Interview Tip:

A good answer is balanced: useful for reasoning, but not always appropriate to expose raw reasoning in product UX.


### Follow-up Questions:

- Why does chain-of-thought help?
- How is it different from simply asking for a long answer?
- When should you avoid chain-of-thought?

---
