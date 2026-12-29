# Large language models

## what is it

Large language models (LLMs) are a category of deep learning models trained on immense amounts of data, making them capable of understanding and generating natural language and other types of content to perform a wide range of tasks.

LLMs work as giant statistical prediction machines that repeatedly predict the next word in a sequence. They learn patterns in their text and generate language that follows those patterns.

## ablitiy

### Emergent Abilities

We consider an ability to be emergent if it is not present in smaller models but is present in larger models.

### In-context Learning

In-context learning (ICL) is an advanced AI capability introduced in the seminal research paper “Language Models are Few-Shot Learners,” which unveiled GPT-3.1 Unlike supervised learning, where a model undergoes a training phase with backpropagation to alter its parameters, ICL relies entirely on pretrained language models and keeps their parameters unchanged.

### Instruction Following

Instruction-Following Eval (IFEval) for large language models. IFEval is a straightforward and easy-to-reproduce evaluation benchmark

### Step by Step Reasoning

It is essential for Large Language Models (LLMs) to address complex problems and enhance robustness and interpretability.

## Limitations & Challenges

1. Hallucinations: They can produce fluent, confident answers that are inaccurate or made up.
2. Limited understanding: They predict likely text rather than understanding meaning and context exactly as people do.
3. Knowledge gaps and outdated information: Their knowledge may be incomplete or stale, and they can miss recent changes.
4. Sensitivity to prompts: Small changes in wording or context can lead to different answers.
5. Bias: Training data can reflect social biases or uneven representation, which may appear in outputs.
6. Weakness with complex reasoning: They can struggle with multi-step logic, subtle constraints, and tasks requiring exact calculations or consistency.
7. Limited context: Long conversations or documents may exceed the model’s context capacity, causing it to miss details.
8. Privacy and security concerns: Sensitive information entered into AI systems may be handled according to the service’s data practices; users should avoid sharing secrets.
9. Unclear explanations: A model may give a plausible rationale that does not faithfully explain how it produced an answer.
10. Cost and environmental impact: Training and running large models requires substantial computing resources, energy, and specialized hardware.
11. Evaluation challenges: A convincing response is not necessarily a correct one, so outputs often need checking—especially for high-stakes decisions.

## how to training

### Pretrainning corpora

Major pretraining corpora include `Common Crawl`, `C4`, `The Pile`, `WebText/OpenWebText`, `FineWeb`, `FineWeb2`, `Dolma`, `RedPajama`, and `ROOTS`.

### Supervised Fine-Tuning (SFT)

It is a method of adapting a pre-trained language model using a smaller dataset containing labeled examples.

### Reinforcement learning from human feedback (RLHF)

It is a technique to align an intelligent agent with human preferences.

## use cases

1. Text generation: LLMs can do all sorts of content creation tasks like drafting emails, blog posts or legal memos in response to prompts.
2. Text summarization: LLMs can summarize long articles, news stories, research reports, corporate documentation and customer history into thorough texts tailored in length to a desired output format and style.
3. Text summarization: LLMs can summarize long articles, news stories, research reports, corporate documentation and customer history into thorough texts tailored in length to a desired output format and style.
4. Code generation: Code assist platforms aid developers in building applications, finding errors in code and uncovering security issues in multiple programming languages, even translating between them.
5. Sentiment analysis: Customer tone is analyzed in order to better understand customer feedback at scale.

## other

[large-language-models](https://www.ibm.com/think/topics/large-language-models)

[llm-fundamentals](https://learn.microsoft.com/en-us/agent-framework/journey/llm-fundamentals)

[Emergent Abilities](https://arxiv.org/abs/2206.07682)

[What is in-context learning](https://www.ibm.com/think/topics/in-context-learning)

[understanding-incontext](https://ai.stanford.edu/blog/understanding-incontext/)

[Language Models are Few-Shot Learners](https://proceedings.neurips.cc/paper/2020/hash/1457c0d6bfcb4967418bfb8ac142f64a-Abstract.html)

[follow instructions](https://openai.com/index/instruction-following/)

[Instruction-Following Evaluation](https://arxiv.org/abs/2311.07911)

[LLM Reasoners](https://arxiv.org/abs/2404.05221)

[Challenges, Limitations, Solutions, and Future Directions](https://www.mdpi.com/2076-3417/15/14/8103)

[Common Corpus](https://arxiv.org/html/2506.01732v1)

[Supervised Fine-Tuning](https://www.geeksforgeeks.org/artificial-intelligence/supervised-fine-tuning-sft-for-llms/)

[wikipedia RLHF](https://en.wikipedia.org/wiki/Reinforcement_learning_from_human_feedback)
