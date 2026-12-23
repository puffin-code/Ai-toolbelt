# Ai-toolbelt
Notes on my learning journey of methods for deep learning science tasks. 

## Curriculum

Populate topic files gradually through lessons.

1. 01-Foundations.md — planned
2. [02-Representation-Learning.md](02-Representation-Learning.md)
3. [03-Transformers.md](03-Transformers.md)
4. [04-Foundation-Models.md](04-Foundation-Models.md)
5. [05-Multimodal-AI.md](05-Multimodal-AI.md)
6. 06-Generative-AI.md — planned
7. [07-Graph-Neural-Networks.md](07-Graph-Neural-Networks.md)
8. 08-Applications.md — planned

## Current checkpoint — 2026-12-23

- **Can explain:** contrastive-learning intuition and false negatives; augmentation choices; frozen encoders and linear probes; CLIP-style image–text alignment, zero-shot classification and encoder compatibility; MAE's core intuition of reconstructing hidden content from visible context. Also: Q, K and V, and why softmax attention depends on the other available keys. Can also trace one score-matrix row to a tile output and explain how information travels in local attention. Can also explain LoRA's frozen base weights, trainable low-rank updates and rank trade-offs. GNNs: graph construction, message-passing hops, graph attention, oversmoothing and graph-level pooling.
- **Introduced:** BYOL's student, momentum teacher, stop-gradient and predictor; DINO's output distributions, centering and sharpening. Consolidation still needed.
- **Can apply (hypothetical experiments):** matching slide-level reports with slide representations; testing centre shortcuts and stain dependence; using linear probes before and after projection to investigate weak zero-shot performance. Also: designing a within-slide coordinate shuffle to test spatial context; comparing LoRA with frozen encoders and full fine-tuning, and deciding whether cached tile embeddings can be reused; designing spatial GNN experiments with degree-preserving randomized edges and complementary handcrafted-feature baselines.
- **Next session:** GNN mechanisms: trace GCN adjacency-based aggregation, GraphSAGE neighbourhood and central-node updates, GAT edge-specific attention, and how edge features affect messages. Revisit full attention, shifted windows and hierarchical pooling as needed.
- **Retrieval question:** if a spatial GNN and a degree-preserving randomized graph perform similarly, what can and cannot be concluded?
- **Still unclear:** independently explaining how DINO's centering and sharpening complement each other; how BYOL's components work together to avoid collapse. Detailed mechanisms of CONCH, TITAN and mSTAR have not yet been studied.
- **Latest session (2026-12-23):** completed the GNN conceptual and experimental-design checkup, scoring 7/7. Can explain and apply graph construction, message passing, graph attention, oversmoothing, pooling, randomized-edge controls and complementary handcrafted features. See [Graph neural networks](07-Graph-Neural-Networks.md), including the Distill introduction reference.
- **Earlier session (2026-12-23):** scored 9/10 on a diagnostic covering representation learning, attention, multimodal fusion, VAEs, adaptation and experimental design. The missed question concerned DINO centering versus momentum; revisit centering and sharpening briefly. Completed LoRA: can explain and apply low-rank adaptation, rank-dependent capacity, Q/K versus V targeting, generalization trade-offs and compatibility with cached embeddings. See [Foundation models](04-Foundation-Models.md#low-rank-adaptation-lora).
- **Previous session (2026-11-19):** used the score matrix to distinguish pairwise scores from per-tile outputs, then traced information across layers with fixed adjacency and shifted windows. Start future attention explanations with the score matrix. See [Transformers](03-Transformers.md#attention-matrices-and-local-attention).
- **Format:** short notes per topic: meaning, uses, pitfalls and tools/methods. Aim for focused 15-minute sessions: at most one brief retrieval question, one new mechanism and one application, followed by short notes. Avoid repeatedly testing demonstrated understanding. Use equations only when they aid reasoning.

Public notes only: exclude private data, institutional paths and unpublished results. Review session notes before committing unless an explicit request authorizes the update.
