# 🟢 SECTION 12: LLM SECURITY, GUARDRAILS, AND SAFETY

This file is important for enterprise and production interviews.

---

## Q1. How do you secure LLM applications?

### Answer:

You secure LLM applications by adding input validation, output filtering, access control, prompt-injection defenses, data-loss prevention, and monitoring. Security must cover both the prompt layer and the system layer.

A secure design usually includes:
- Authentication and authorization
- Context filtering
- Policy enforcement
- Logging and alerting
- Safe tool execution


### Key Points:

- Input validation
- Output moderation
- Access control
- Monitoring and logging

### Interview Tip:

Think beyond the model. Security is a system problem, not only a prompt problem.


### Follow-up Questions:

- What is prompt injection?
- How do you prevent data leakage?
- What are LLM guardrails?

---

## Q2. What is prompt injection?

### Answer:

Prompt injection is an attack where a malicious user attempts to override the model’s instructions by placing hidden or conflicting commands in the input or retrieved context.

This is dangerous in RAG systems because the model may trust retrieved text that contains malicious instructions.


### Key Points:

- Attack on instruction hierarchy
- Can hijack model behavior
- Risky in tool-using and RAG systems
- Needs filtering and policy controls

### Interview Tip:

Mention that retrieved documents can also be hostile. That shows real-world thinking.


### Follow-up Questions:

- How do you defend against prompt injection?
- Why is prompt injection a problem in RAG?
- What should be considered trusted context?

---

## Q3. What are guardrails?

### Answer:

Guardrails are policy and technical controls that keep the model within safe and acceptable behavior. They can limit unsafe topics, force structured output, block disallowed actions, and catch policy violations before responses reach users.

Think of guardrails as the safety rail around a powerful but unpredictable system.


### Key Points:

- Policy enforcement layer
- Prevents unsafe or invalid outputs
- Supports structured responses
- Critical for enterprise deployment

### Interview Tip:

A recruiter will like that you frame guardrails as product safety, not just compliance.


### Follow-up Questions:

- How are guardrails implemented?
- What is the difference between moderation and guardrails?
- When do guardrails fail?

---
