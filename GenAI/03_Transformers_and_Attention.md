# 🟢 SECTION 3: TRANSFORMERS AND ATTENTION

Transformers are the architecture behind most modern LLMs. This file should let you explain them clearly.

---

## Q1. What is a transformer model?

### Answer:

A transformer is a neural network architecture built for sequence data. Its main breakthrough is self-attention, which lets the model look at all tokens in a sequence and decide which ones matter most.

Unlike older RNN-based models, transformers process tokens in parallel, which makes training much faster and better suited for large-scale language modeling.

```mermaid
graph LR
    subgraph Transformer ["Transformer Architecture"]
        Input[Input Tokens] --> Emb[Embedding + Positional Encoding]
        Emb --> Encoder[Encoder Stack]
        Encoder --> Latent[Latent Representation]
        Latent --> Decoder[Decoder Stack]
        Decoder --> Output[Output Probability]
    end

    style Transformer fill:#f9f,stroke:#333,stroke-width:2px
```



### Key Points:

- Core architecture of modern LLMs
- Uses self-attention
- Processes tokens in parallel
- More scalable than RNNs

### Interview Tip:

Say why it matters: speed, scale, and long-range dependency handling.


### Follow-up Questions:

- How does self-attention work?
- Why are transformers better than RNNs?
- What is the difference between encoder and decoder?

---

## Q2. How does the attention mechanism work in transformer models?

### Answer:

Attention helps the model decide how much each token should focus on other tokens in the same sequence. For each token, the model creates query, key, and value vectors. It compares queries with keys to compute relevance scores, then combines values using those scores.

In simple words:
- Value = the information I provide

```mermaid
graph TD
    subgraph Self_Attention ["Self-Attention Mechanism"]
        Input[Token Input] --> Q[Query Vector]
        Input --> K[Key Vector]
        Input --> V[Value Vector]
        
        Q --> Score["Dot Product (Q x K)"]
        K --> Score
        Score --> Softmax["Softmax (Attention Weights)"]
        Softmax --> WeightedV["Weighted Sum (Weights x V)"]
        V --> WeightedV
        WeightedV --> Output[Contextual Embedding]
    end

    style Self_Attention fill:#bbf,stroke:#333,stroke-width:2px
```

This is why transformers are good at understanding context.



### Key Points:

- Computes token relevance
- Uses query, key, and value vectors
- Improves contextual understanding
- Handles long-range dependencies better

### Interview Tip:

A strong answer should include the Q-K-V analogy. It is easy to remember and interviewer-friendly.


### Follow-up Questions:

- What is multi-head attention?
- Why is attention expensive?
- What is the attention formula?

---

## Q3. What is the difference between encoder and decoder in transformers?

### Answer:

The encoder reads and understands the input sequence, while the decoder generates the output sequence. Encoder-only models are often used for understanding tasks, and decoder-only models are often used for text generation.

Examples:
- Encoder style: classification, retrieval, embeddings
- Decoder style: next-token generation, chat, code generation


### Key Points:

- Encoder understands input
- Decoder generates output
- Different model families use different stacks
- Decoder-only models are common in chat LLMs

### Interview Tip:

If the interviewer asks about GPT-style models, mention that they are decoder-only.


### Follow-up Questions:

- Why are decoder-only models popular for chatbots?
- What is masked attention?
- How does an encoder-decoder model differ from decoder-only?

---

## Q4. Compare different attention mechanisms and their trade-offs.

### Answer:

Full attention is highly expressive but expensive because its cost grows with sequence length. Sparse attention reduces computation by attending to only selected tokens. Linear attention approximates full attention to improve efficiency. FlashAttention improves memory efficiency and speed in practice.

Trade-off summary:
- Full attention: best fidelity, highest cost
- Sparse attention: efficient, may lose some context
- Linear attention: faster, but approximate
- FlashAttention: practical optimization for training and inference


### Key Points:

- Different attention types optimize for different goals
- Full attention is most expensive
- Sparse and linear attention reduce cost
- FlashAttention improves memory efficiency

### Interview Tip:

Recruiters love trade-off answers. Mention compute, memory, and accuracy together.


### Follow-up Questions:

- Why does attention become expensive with long context?
- What is FlashAttention used for?
- Which attention type is best for long documents?

---
