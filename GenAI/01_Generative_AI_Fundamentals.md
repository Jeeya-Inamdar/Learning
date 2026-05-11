# 🟢 SECTION 1: GENERATIVE AI FUNDAMENTALS

This section covers the core concepts you need to explain confidently in a GenAI interview.

---

## Q1. What is Generative AI?

### Answer:

Generative AI is a type of artificial intelligence that creates new content instead of only classifying or predicting labels. It learns patterns from data and uses those patterns to generate text, images, code, audio, or video.

In an interview, answer this as a creator system, not just a classifier:
- Traditional AI often predicts a category.
- Generative AI produces a new artifact.

Example: a chatbot writing an email, an image model creating a design, or an assistant generating code.

```mermaid
graph TD
    subgraph Traditional_AI ["Traditional AI (Discriminative)"]
        Data1[Data Input] --> Model1[Model]
        Model1 --> Class[Classification / Prediction]
        Class --> Output1["'It is a Cat' / 'Price will rise'"]
    end

    subgraph Generative_AI ["Generative AI (Generative)"]
        Data2[Data Input] --> Model2[Model]
        Model2 --> Gen[Generation]
        Gen --> Output2["New Image of a Cat / New Email Draft"]
    end

    style Traditional_AI fill:#f9f,stroke:#333,stroke-width:2px
    style Generative_AI fill:#bbf,stroke:#333,stroke-width:2px
```



### Key Points:

- Creates new content
- Learns patterns from training data
- Can generate text, image, audio, video, and code
- Usually powered by deep learning models

### Interview Tip:

Start with one crisp line: “Traditional AI predicts, generative AI creates.” Then give one practical example.


### Follow-up Questions:

- How is Generative AI different from traditional AI?
- What are real-world applications of Generative AI?
- What are the limitations of Generative AI?

---

## Q2. How is Generative AI different from traditional AI?

### Answer:

Traditional AI is usually built for recognition or decision-making tasks such as classification, ranking, or forecasting. Generative AI is built to produce new outputs.

The strongest interview answer is to compare them by behavior:
- Traditional AI: “What is this?”
- Generative AI: “Create something similar.”

Traditional models are often task-specific and trained for one narrow job. Generative models are broader and can adapt to many tasks through prompting or fine-tuning.


### Key Points:

- Traditional AI predicts or classifies
- Generative AI produces content
- GenAI is often more flexible
- Traditional AI is usually more deterministic

### Interview Tip:

Do not just say “one is old and one is new.” Explain the difference in objective, output, and flexibility.


### Follow-up Questions:

- What is the difference between machine learning and generative AI?
- Why does generative AI hallucinate?
- Which problems are better solved by classical AI?

---

## Q3. Define natural language processing (NLP).

### Answer:

NLP is the branch of AI that helps machines understand, interpret, and generate human language. It includes tasks like translation, sentiment analysis, question answering, summarization, and information extraction.

In the GenAI world, NLP became much more powerful after transformer-based LLMs replaced older rule-based and feature-engineering-heavy approaches.


### Key Points:

- Focuses on human language
- Includes understanding and generation
- Covers translation, QA, summarization, and more
- Modern NLP is dominated by transformers and LLMs

### Interview Tip:

If asked in an interview, connect NLP to business use cases like support bots, search, and document automation.


### Follow-up Questions:

- How do transformers improve NLP?
- What is tokenization in NLP?
- How does NLP relate to large language models?

---

## Q4. What is deep learning and its relationship to AI?

### Answer:

Deep learning is a subset of machine learning that uses multi-layer neural networks to learn representations from data. It is one of the biggest reasons generative AI became practical at scale.

Deep learning matters because it learns features automatically instead of relying on manual feature engineering.

```mermaid
graph TD
    AI[Artificial Intelligence] --> ML[Machine Learning]
    ML --> DL[Deep Learning]
    DL --> GenAI[Generative AI]

    style AI fill:#fdf,stroke:#333,stroke-width:1px
    style ML fill:#fbf,stroke:#333,stroke-width:1px
    style DL fill:#dbf,stroke:#333,stroke-width:1px
    style GenAI fill:#bbf,stroke:#333,stroke-width:2px
```



### Key Points:

- Subset of machine learning
- Uses neural networks with many layers
- Learns features automatically
- Foundation for modern GenAI

### Interview Tip:

A strong answer shows hierarchy. Interviewers like candidates who can place concepts in the right layer.


### Follow-up Questions:

- Why is deep learning important for transformers?
- What is the difference between deep learning and machine learning?
- Why did deep learning outperform classical ML on language tasks?

---
