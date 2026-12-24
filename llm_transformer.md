# transformer

Transformers is the model-definition framework for machine learning models in text, computer vision, audio, video, and multimodal tasks.

## Attention

In natural language processing, importance is represented by weights assigned to each word in a sentence.

## Dot-product attention

three matrices:

1. `Q`uery
2. `K`ey
3. `V`alue

### Masking

Mask future positions for autoregressive generation. (eg: GPT)

### Multi-head

Run multiple sets of attention in parallel, so the model can focus on different subspaces/different relationship patterns at the same time

### Self-attention

Q, K, and V all come from the same sequence and measure the relationships between elements within the sequence; they’re at the core of Transformers.

## Encoder–decoder

Like earlier seq2seq models, the original transformer model used an encoder–decoder architecture.

`seq2seq` is a family of approaches that uses sequence transformation,it turns an input sequence into an output sequence

An `encoder` consists of an embedding layer, followed by multiple encoder layers.

Each encoder layer consists of two major components: a self-attention mechanism and a feed-forward layer.

A `decoder` consists of an embedding layer, followed by multiple decoder layers, followed by an un-embedding layer.

Each decoder consists of three major components: a causally masked self-attention mechanism, a cross-attention mechanism, and a feed-forward neural network.

A `feed-forward layer` (FFN, also called a dense/MLP layer) is the simplest building block in a neural network: every input is multiplied by a weight matrix, and the output passes straight through to the next layer — no recurrence, no attention, no skipping back. Hence "feed-forward."

`Layer Normalization` (LayerNorm) is a technique that normalizes the activations of a single sample across its features, making training more stable and faster to converge.

* `BatchNorm` — normalizes across the batch dimension (each feature, all examples). Depends on batch size, breaks with variable-length sequences, awkward at inference.

* `LayerNorm` — normalizes across the feature dimension of a single example. Independent of batch size, so it works the same in training and inference — which is why Transformers use it.

A `residual neural network` (also referred to as a residual network or ResNet) is a deep learning architecture in which the layers learn residual functions with reference to the layer inputs.

## Architecture

```txt

Encoder (stacks N identical layers):
  each layer =
    ├── Multi-Head Self-Attention  →  wrapped in a RESIDUAL connection
    ├── LayerNorm
    ├── Feed-Forward Network (FFN) →  wrapped in a RESIDUAL connection
    └── LayerNorm

Decoder = same as encoder, PLUS:
    ├── Masked Self-Attention (can't see future tokens)
    └── Cross-Attention (attends to encoder's output)

```

## other

[Transformer_(deep_learning)](https://en.wikipedia.org/wiki/Transformer_(deep_learning))

[Attention_(machine_learning)](https://en.wikipedia.org/wiki/Attention_(machine_learning))

[Attention is All You Need](https://papers.nips.cc/paper_files/paper/2017/hash/3f5ee243547dee91fbd053c1c4a845aa-Abstract.html)
