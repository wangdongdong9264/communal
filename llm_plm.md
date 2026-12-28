# PLM (Pre-trained Language Model)

Pre-trained models are AI models trained on large datasets and fine-tuned for specific tasks.

## Encoder-Only

Representatives of this family of models include:

BERT
DistilBERT
ModernBERT

## Decoder-Only

Representatives of this family of models include:

Hugging Face SmolLM Series
Meta’s Llama Series
Google’s Gemma Series
DeepSeek’s V3

## Encoder-Decoder

Encoder-decoder models also called `sequence-to-sequence` models

At each stage, the attention layers of the encoder can access all the words in the initial sentence, whereas the attention layers of the decoder can only access the words positioned before a given word in the input.

Representatives of this family of models include:

BART
mBART
Marian
T5

## Core comparison

| Dimension | Encoder-Only | Encoder-Decoder | Decoder-Only |
| --- | --- | --- | --- |
| Attention Mechanism | Bidirectional | Bi-dir Encoder + Causal Decoder + Cross-Attn | Causal (Unidirectional) |
| Pre-training Objective | MLM (Masked Language Modeling) | Span Denoising / Reconstruction | Next Token Prediction |
| Best For | Classification, NER, Similarity | Translation, Summarization, Paraphrasing | Generation, Chat, Reasoning, Code |
| Weaknesses | Free-form generation | Pure understanding tasks | Pure classification (at small scale) |
| Representative Models | BERT, RoBERTa | T5, BART | GPT-4, LLaMA, Qwen |
| Parameter Efficiency | High (single stack) | Low (two stacks) | High (single stack) |
| Scalability | Moderate | Moderate | ⭐ Best |
| Current Status | Niche / Specific use cases | Specific use cases | 🔥 Mainstream Dominance |

## Choosing the right architecture

| Task | Suggested Architecture | Examples |
| --- | --- | --- |
| Text classification (sentiment, topic) | Encoder | BERT, RoBERTa |
| Text generation (creative writing) | Decoder | GPT, LLaMA |
| Translation | Encoder-Decoder | T5, BART |
| Summarization | Encoder-Decoder | BART, T5 |
| Named entity recognition | Encoder | BERT, RoBERTa |
| Question answering (extractive) | Encoder | BERT, RoBERTa |
| Question answering (generative) | Encoder-Decoder or Decoder | T5, GPT |
| Conversational AI | Decoder | GPT, LLaMA |

## other

[Pre-trained Models](https://medium.com/@elifbeyzatok/pre-trained-models-and-llms-193fae77034a)

[Encoder-Decoder vs. Decoder-Only](https://medium.com/@qmsoqm2/auto-regressive-vs-sequence-to-sequence-d7362eda001e)

[encoder-models](https://huggingface.co/learn/llm-course/en/chapter1/6#encoder-models)

[Decoder-Only or Encoder-Decoder](https://arxiv.org/pdf/2304.04052)

[Zero-Shot Generalization](https://arxiv.org/abs/2204.05832)
