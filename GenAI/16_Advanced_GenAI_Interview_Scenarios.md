# 🟢 SECTION 16: ADVANCED GENAI INTERVIEW SCENARIOS

This file is for design rounds and follow-up questions that go beyond definitions.

---

## Q1. How would you design a production-grade RAG system architecture?

### Answer:

For a production-grade RAG system, I would design separate services for ingestion, indexing, retrieval, reranking, generation, and monitoring.

I would also include:
- Document parsing and cleaning
- Chunking strategy
- Embedding generation
- Vector store plus keyword fallback
- Re-ranking
- Prompt assembly
- Guardrails
- Logging and evaluation

The design should optimize for accuracy, latency, and operational visibility.


### Key Points:

- Separate pipeline stages
- Hybrid retrieval
- Re-ranking and grounding
- Monitoring and evaluation
- Latency and cost optimization

### Interview Tip:

In architecture interviews, show how you would make the system robust, not just functional.


### Follow-up Questions:

- How do you measure RAG quality?
- How do you reduce hallucination in production?
- How do you design fallback responses?

---

## Q2. When should you use RAG versus fine-tuning for LLM customization?

### Answer:

Use RAG when the knowledge changes frequently or when you need traceable answers from source documents. Use fine-tuning when you want to change style, structure, or task behavior in a stable domain.

A common practical answer is that many real systems use both:
- Fine-tuning for behavior
- RAG for knowledge


### Key Points:

- RAG is best for dynamic knowledge
- Fine-tuning is best for behavior shaping
- They can be combined
- Choice depends on update frequency and cost

### Interview Tip:

Interviewers like candidates who can choose tools based on the problem, not preference.


### Follow-up Questions:

- Can you combine RAG and fine-tuning?
- What is cheaper to maintain?
- Which is better for company docs?

---

## Q3. How do you secure LLM applications in an enterprise environment?

### Answer:

I would secure the application with authentication, authorization, input sanitization, prompt-injection defense, retrieval filtering, output moderation, and audit logging. If the system uses tools, I would also restrict tool permissions and enforce allow-lists.

The goal is to protect both the user and the company data.


### Key Points:

- Identity and access control
- Input and retrieval filtering
- Tool permission control
- Audit logging and monitoring

### Interview Tip:

A strong answer shows you understand both model risk and application risk.


### Follow-up Questions:

- How do you prevent prompt injection?
- How do you protect private documents?
- What should be logged in production?

---
