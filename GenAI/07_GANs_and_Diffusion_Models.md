# 🟢 SECTION 7: GANS AND DIFFUSION MODELS

This file should help you explain generative image modeling clearly, especially GAN diversity problems.

---

## Q1. What are GANs (Generative Adversarial Networks)?

### Answer:

GANs are generative models made of two networks that compete with each other: a generator and a discriminator. The generator tries to create fake samples that look real, while the discriminator tries to detect whether a sample is real or fake.

The competition pushes the generator to improve until it creates very realistic outputs.


### Key Points:

- Two-network adversarial setup
- Generator creates fake data
- Discriminator detects fake vs real
- Used heavily in image generation

### Interview Tip:

Explain GANs as a competitive game. That is easier to remember and easy to explain under pressure.


### Follow-up Questions:

- How do GANs work?
- What is the generator and discriminator?
- Why are GANs hard to train?

---

## Q2. Explain how GANs work.

### Answer:

Training GANs is an alternating process.

1. The generator starts from random noise and makes a fake sample.
2. The discriminator compares fake samples with real samples.
3. The discriminator learns to classify correctly.
4. The generator learns from the discriminator's feedback.
5. Both improve over many rounds.

The key idea is that the generator only gets better because the discriminator keeps challenging it.


### Key Points:

- Alternating training loop
- Generator starts from noise
- Discriminator provides feedback
- Both models improve through competition

### Interview Tip:

A concise recruiter-style answer is: “GANs learn by playing a zero-sum game.”


### Follow-up Questions:

- What causes training instability in GANs?
- What is mode collapse?
- How do you stabilize GAN training?

---

## Q3. What is mode collapse in GANs and what are proven solutions for it?

### Answer:

Mode collapse happens when the generator learns to produce only a small variety of outputs that repeatedly fool the discriminator. Instead of covering the full data distribution, it collapses into a few common patterns.

For example, a face GAN may keep generating nearly identical faces.

Common mitigation techniques:
- Wasserstein GAN (WGAN)
- Mini-batch discrimination
- Spectral normalization
- Feature matching
- Progressive growing

This is a classic interview question because it tests whether you understand real training failure modes, not just definitions.


### Key Points:

- Low diversity generation
- Generator exploits discriminator weaknesses
- A distribution coverage problem
- Several stabilization techniques exist

### Interview Tip:

Say “mode collapse is not just a bug; it is a symptom of adversarial imbalance.” That sounds strong in interviews.


### Follow-up Questions:

- Why are GANs unstable?
- Why does WGAN help?
- Why are diffusion models often preferred today?

---

## Q4. Compare diffusion models with GANs; what are the key differences?

### Answer:

GANs generate samples in one shot through adversarial training, while diffusion models generate by gradually denoising random noise over many steps.

Key differences:
- GANs are usually faster at inference
- Diffusion models are usually more stable to train
- GANs can suffer from mode collapse
- Diffusion models often achieve better diversity and controllability

In practice, diffusion models became very popular for high-quality image generation.


### Key Points:

- GANs are one-shot generators
- Diffusion is iterative denoising
- GANs are harder to stabilize
- Diffusion usually offers better diversity

### Interview Tip:

Interviewers want trade-offs. Mention speed, stability, diversity, and training complexity together.


### Follow-up Questions:

- Why do diffusion models need many steps?
- What is Stable Diffusion?
- When would you still choose GANs?

---
