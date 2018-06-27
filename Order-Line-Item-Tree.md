# Order Line Item Tree (Draft)

The order line item tree is the structure that represent the details of an order or cart. Building and balancing this tree is the most important part in keeping the order detail consistent.

## Balancing node

The act of balancing is basically making a node's amount related fields consistent with its children. Depending on where the node is in the tree, the act of balancing can either treat the current node as the source of truth or it can treat its children as the source of truth.