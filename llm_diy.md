# DIY LLM

## llama

it is by Meta(facebook)

## trainning Tokenizer

LLMs can't read characters directly; you first need to train a BPE (Byte Pair Encoding) tokenizer.

* Input: Prepare a plain text corpus (like TinyShakespeare or a small-scale Wiki dataset).
* Execution: Run the tokenizer training script to generate tokenizer.json.
* Validation: Test with `tokenizer.encode("Hello world")` to see if it splits correctly.

## model implementation

This is the part with the most code, so it's recommended to check each module one by one:

* Check if RMSNorm implements the correct scaling factor.
* Check if RoPE's complex rotation logic is correct.
* Check if the Attention mechanism correctly implements the Mask (to prevent seeing future information).

### RMSNorm

### RoPE

### Attention

RoPE adds position information by rotating query and key vectors, while RMSNorm rescales activations using their root-mean-square magnitude. In a common attention setup, Q and K are projected, normalized, then rotated before attention; V is typically not rotated.

## pretrain a small LLM

Execution: Run the training script.

Monitoring: Use TensorBoard to see if the Loss decreases smoothly. For the 215M model, if the Loss fluctuates wildly during the first few hundred steps but then stabilizes, it means the implementation is basically correct.

## other

[meta](https://www.meta.ai)

[Large Language Model Meta AI](https://en.wikipedia.org/wiki/Llama_(language_model))

[how-to-build-llm](https://labelyourdata.com/articles/llm-fine-tuning/how-to-build-llm)

[tensorboard](https://www.tensorflow.org/tensorboard)

[Byte-pair encoding](https://en.wikipedia.org/wiki/Byte-pair_encoding)

[RMSNorm (Root Mean Square Normalization)](https://vivarium.sh/wiki/wiki/RMSNorm.html)

[Exploring SwiGLU](https://medium.com/@s_boudefel/exploring-swiglu-the-activation-function-powering-modern-llms-9697f88221e7)

[code](https://github.com/wangdongdong9264/diy_llm)
