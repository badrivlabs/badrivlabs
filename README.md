# Badriv Labs

**Small cuts. Open weights.**

We work on abliteration: finding the direction inside an open-weight model that drives refusals, and removing it with the smallest edit that does the job. The goal is fewer false refusals without making the model worse at everything else.

### What every release will include

- **A before/after table** against the untouched base model: refusals, false refusals, reasoning, code
- **What changed:** the layers and projections edited, and KL divergence from the base
- **A way to check it:** `reproduce.json` and `SHA256SUMS`
- **Commands to run it** in llama.cpp, Ollama or vLLM

If an edit hurts the model, the table will show it.

### Status

Just getting started. The first release is in the works.

### Find us

[Hugging Face](https://huggingface.co/badrivlabs) for models · GitHub for code

<sub>Each model keeps its base model's license and usage terms. Fewer refusals means more responsibility for whoever deploys it: add your own safeguards, and follow the law where you are.</sub>
