# 🟢 SECTION 4: TOKENIZATION AND EMBEDDINGS

This file covers the bridge between raw text and model input.

---

## Q1. What is a token?

### Answer:

A token is the smallest unit of text processed by an LLM. It can be a word, subword, character, or even punctuation depending on the tokenizer.

For example, the word “unbelievable” may be split into smaller subword tokens. LLMs do not read plain text directly; they read token IDs.


### Key Points:

- Smallest unit processed by LLMs
- Can be a word, subword, or character
- Converted into token IDs
- Affects cost and context length

### Interview Tip:

Always mention that tokens are what the model actually sees, not raw words.


### Follow-up Questions:

- What is tokenization?
- Why is token count important?
- How does tokenization affect model cost?

---

## Q2. What is tokenization and why is it critical for LLMs?

### Answer:

Tokenization is the process of converting text into tokens so the model can process it. It is critical because it affects context window usage, cost, multilingual handling, and overall model performance.

A poor tokenizer can make a model less efficient or less accurate, especially for rare words, code, and non-English text.


### Key Points:

- Converts text into model-readable units
- Impacts cost and context usage
- Affects multilingual behavior
- Critical for code and text understanding

### Interview Tip:

In interviews, connect tokenization to both engineering cost and model quality.


### Follow-up Questions:

- What are BPE and SentencePiece?
- Why do different models have different tokenizers?
- How does tokenization affect context window?

---

## Q3. What is an embedding?

### Answer:

An embedding is a dense vector representation of text, a word, a sentence, or a document that captures semantic meaning. Similar concepts end up near each other in vector space.

Embeddings are essential for:
- Semantic search
- Retrieval
- Clustering
- Recommendation
- RAG pipelines


### Key Points:

- Dense vector representation
- Captures semantic meaning
- Used for search and retrieval
- Foundation of vector databases

### Interview Tip:

A recruiter will expect you to explain embeddings as meaning-preserving vectors, not just “numbers.”


### Follow-up Questions:

- How are embeddings used in RAG?
- What is cosine similarity?
- Why are embeddings better than keyword search in many cases?

---

## Q4. What is cosine similarity and why is it used?

### Answer:

Cosine similarity measures how close two vectors are in direction, which makes it useful for comparing embeddings. It is widely used in semantic search because it tells us whether two pieces of text are conceptually similar.

In GenAI systems, this is often the core scoring method used to retrieve the most relevant chunks.


### Key Points:

- Compares vector direction
- Measures semantic closeness
- Common in retrieval systems
- Useful for ranking search results

### Interview Tip:

Link cosine similarity to real retrieval pipelines, not just math.


### Follow-up Questions:

- What is the difference between cosine similarity and Euclidean distance?
- Why are embeddings normalized?
- How does similarity search work in vector databases?

---
