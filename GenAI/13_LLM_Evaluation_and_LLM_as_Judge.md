# 🟢 SECTION 13: LLM EVALUATION AND LLM AS JUDGE

This section helps you show that you can measure quality instead of guessing it.

---

## Q1. How do you evaluate large language models?

### Answer:

LLM evaluation should check correctness, faithfulness, helpfulness, safety, latency, and cost. You can evaluate through benchmark datasets, human review, automated metrics, and production feedback.

The best interview answer is that there is no single metric. You need a mix of offline and online evaluation.


### Key Points:

- Correctness and faithfulness
- Safety and helpfulness
- Latency and cost
- Human and automated evaluation

### Interview Tip:

Say that model quality is multi-dimensional. That sounds like production experience.


### Follow-up Questions:

- What are common evaluation metrics?
- How do you detect hallucination?
- Why is human evaluation still needed?

---

## Q2. How do you evaluate large language models and explain 'LLM as a judge'?

### Answer:

LLM-as-a-judge means using one model to evaluate another model’s output using a rubric. It is useful for scale because human review is expensive.

It works best when the rubric is clear and the judging model is calibrated. It should not replace human judgment for high-stakes cases, but it is very useful for rapid iteration.


### Key Points:

- Automated quality evaluation
- Uses a rubric
- Fast and scalable
- Should be calibrated against human judgment

### Interview Tip:

Mention that it is useful, but not perfect. Interviewers like balanced answers.


### Follow-up Questions:

- What are the risks of LLM-as-judge?
- How do you calibrate an evaluation model?
- When should human review override model review?

---

## Q3. What is hallucination and how do you evaluate faithfulness?

### Answer:

Hallucination is when the model produces fluent but incorrect or unsupported information. Faithfulness measures whether the output is grounded in the provided context or source data.

In RAG systems, faithfulness is especially important because the answer should reflect the retrieved documents, not the model’s guess.


### Key Points:

- Hallucination = unsupported output
- Faithfulness = grounded in context
- Critical for RAG and enterprise AI
- Needs both automatic and human evaluation

### Interview Tip:

The best interview answer connects hallucination directly to retrieval quality and prompt control.


### Follow-up Questions:

- Why do LLMs hallucinate?
- How does RAG reduce hallucination?
- How do you test for hallucination in production?

---
