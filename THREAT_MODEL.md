System: GCN trained for node classification on Cora.

Assets: training labels, training nodes, graph edges, node features, model params.

Adversary goal: reduce test accuracy OR targeted misclassification (optional later).

Adversary capability (MVP):

Can poison a small budget b by flipping labels of training nodes and/or injecting/removing edges in the training graph.

Constraints: poisoning budget b ∈ {0.5%, 1%, 2%, 5%} of training nodes or edges.

Out of scope (MVP): adaptive optimization-based poisoning, feature poisoning, stealth constraints.