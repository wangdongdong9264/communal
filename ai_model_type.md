# Special tag in the name of LLM

It's not an official technical term. It's more of a community term for a type of model.

## Category

### Abliterated

**Abliterated** is a **specific surgical method** that deletes the "refusal direction" directly from a model's weights without retraining. By comparing internal layer activations on harmless vs. harmful prompts, it mathematically subtracts the refusal vector, though manual or brute-force edits can degrade reasoning and math performance.

### Uncensored

**Uncensored** is the **umbrella term** for any model modified to refuse fewer requests. It covers traditional fine-tuning (like Dolphin datasets that train out refusals) as well as newer weight-editing techniques.

### Heretic

**Heretic** is an **automated optimization tool** (by Weidmann) that performs abliteration using Bayesian optimization (Optuna TPE). Instead of applying a uniform edit, it runs hundreds of trials to co-minimize refusals and KL divergence (drift from the original model), preserving nearly 100% of the base model's intelligence.

## Comparison

Technical & Quality

| Feature | Traditional Uncensored (Fine-Tuned) | Standard Abliterated | Heretic (Optimized Abliteration) |
| :--- | :--- | :--- | :--- |
| **Category** | Broad category / SFT method | Specific weight-editing technique | Automated abliteration tool |
| **How It Works** | Retrains the model on curated, refusal-free datasets | Identifies and subtracts a single refusal vector across layers | Uses Optuna TPE across ~200 trials to tune per-layer edit strengths |
| **Intelligence Loss** | Low to moderate (depends on dataset quality) | Moderate to high (brute-force edits can drop math/reasoning scores by 10–20+ points) | Negligible (near-zero KL divergence; keeps base reasoning intact) |
| **Personality Drift** | High (adopts the tone of the fine-tune dataset) | Moderate (uniform weight shifts can alter style) | Minimal (explicitly optimizes to match the original model's outputs) |
| **Compute Needed** | High (requires multi-GPU training runs) | Very low (minutes on a single consumer GPU) | Low (~30–40 minutes on an RTX 3090 for a 4B model) |

## Summary

Heretic is the perfect balance between Abliterated and Uncensored

Chatting, writing stories, reading news → Uncensored / Heretic, more lively

Writing code, doing math derivations, handling complex instructions → Abliterated, obvious advantage

## other

[heretic-vs-abliterated-uncensored-llm-comparison](https://privatellm.app/blog/heretic-vs-abliterated-uncensored-llm-comparison)

[abliterated-models-guide](https://locallyuncensored.com/blog/abliterated-models-guide.html)

[abliteratedmodels.org](https://abliteratedmodels.org/methodology/)

[heretic-project](https://heretic-project.org)
