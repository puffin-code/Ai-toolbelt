# Graph neural networks (GNNs)

Status: **Can explain and apply** to hypothetical experiments (2026-12-23; 7/7 on concept and experimental-design questions).

## Graph construction and message passing

- **Meaning** — Nodes represent entities (e.g. segmented cells or image tiles), with feature vectors describing them. Edges define which nodes can exchange messages. Each standard local message-passing layer aggregates information from neighbouring nodes and updates the receiving node. After L layers, a node can incorporate information from up to L graph hops away.
- **Uses** — Contextualize cell or tile embeddings using tissue architecture. Radius graphs encode a fixed physical neighbourhood; k-nearest-neighbour graphs connect a specified number of neighbours; cell-type-restricted graphs impose biological assumptions about relevant interactions.
- **Pitfalls** — Graph topology is an inductive bias. In sparse tissue, nearest-neighbour edges may span large physical distances and obscure spatial separation. Physical distance is not automatically available to the network from adjacency alone. Consider radius thresholds or distance as an edge feature. Multiple layers can cause oversmoothing: distinct node representations become increasingly similar under repeated aggregation, potentially diluting rare local patterns.
- **Methods** — Compare graph constructions; vary message-passing depth; consider residual or skip connections to help preserve local features.

## Graph attention and slide-level pooling

- **Meaning** — A standard graph attention network (GAT) learns relative weights for messages along existing edges. Like masked self-attention, it cannot directly exchange messages between unconnected nodes in a single layer. Unlike full attention, its candidate neighbours are restricted by graph topology.
- **Uses** — Learn which neighbours provide useful context. Pool contextualized node embeddings into fixed-length graph/slide representations for downstream tasks such as recurrence prediction.
- **Pitfalls** — Attention weights do not establish causal importance. Mean pooling may dilute rare informative patterns; sum pooling is sensitive to node count; max pooling captures strongest feature activations; attention pooling may emphasize rare patterns but does not guarantee it.
- **Methods** — Compare mean, sum, max or attention pooling with matched input features and evaluation protocols.

## Testing the value of spatial architecture

Status: **Can apply** to hypothetical experiments.

- **Meaning** — Better performance of a GNN versus ordinary MIL does not alone establish that spatial connectivity is responsible for the improvement.
- **Uses** — Test the contribution of real tissue topology using a degree-preserving randomized graph as a control. Compare handcrafted spatial features, GNN embeddings and their combination to assess possible complementary predictive value.
- **Pitfalls** — Train and evaluate both real and randomized graph models using matched patient-level splits, graph feature sets and architectures; repeat randomization and quantify uncertainty. If real and randomized edges perform similarly, there is limited evidence that genuine connectivity explains the gain. Improvement from combining handcrafted and learned features does not prove statistical independence or a novel biological mechanism.
- **Methods** — Matched MIL baseline, true-vs-randomized edges, handcrafted-feature baseline, combined model and external validation.

**Reference** — [A Gentle Introduction to Graph Neural Networks (Distill, 2021)](https://distill.pub/2021/gnn-intro/).

**Retrieval question** — If a GNN trained on degree-preserving randomized edges performs similarly to the real spatial graph, what can and cannot be concluded?

**Resume** — Go beyond the conceptual overview: trace GCN adjacency-based aggregation, GraphSAGE neighbour/central-node updates, GAT edge-specific weighting and the role of edge features (physical distance or biological relationships).
