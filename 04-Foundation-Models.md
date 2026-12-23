# Foundation models

## Low-rank adaptation (LoRA)

Status: **Can explain and apply** to hypothetical experiments (2026-12-23).

- **Meaning** — Keep pretrained weights W frozen and learn an additive update proportional to B × A. For a 1024 × 1024 layer at rank 8, B is 1024 × 8 and A is 8 × 1024: 16,384 trainable weights versus 1,048,576 for full fine-tuning of that matrix. Higher rank permits more expressive updates without changing output dimensions.
- **Uses** — Adapt pretrained representations to a downstream task with fewer trainable parameters. Compare frozen encoders, LoRA at different ranks and full fine-tuning using matched patient splits and downstream architectures.
- **Pitfalls** — Fewer trainable parameters do not guarantee generalization or preservation of pretrained knowledge. Rank and target layers matter. LoRA inside a tile encoder changes its outputs during training, so cached final tile embeddings cannot be used to train those upstream adapters. LoRA in a pretrained slide aggregator can reuse frozen tile embeddings. Training may still require substantial activation memory.
- **Tools / methods** — [Hugging Face PEFT](https://github.com/huggingface/peft); [original LoRA implementation](https://github.com/microsoft/LoRA).

For a fixed input to an attention head, adapting Q and K changes the score matrix while leaving projected V unchanged if V is frozen. Adapting V changes the information available for aggregation. LoRA can also target other linear layers.

**Retrieval question** — Why can LoRA in a slide aggregator reuse cached tile embeddings while LoRA inside the tile encoder generally cannot?

**Resume** — Graph neural networks: connect local attention and adjacency matrices to message passing.
