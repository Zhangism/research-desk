---
aliases: [mixed LoRA batching, heterogeneous adapter batching]
type: method
tags: [model-deployment, parameter-efficient-fine-tuning]
summary: Requests that share a base model can compute the base output together, compute updates per adapter, and add them back in the original order.
created: 2026-12-31
updated: 2026-12-31
---

# Batching mixed adapters

Requests in one batch can share the computation of the base model while using their own low-rank adapters. With a fixed adapter, use [[Weight merging for low-rank updates]]. With mixed requests, separating shared from adapter-specific computation makes it easier to keep one large batch.

## Steps

1. Stack the samples as columns of a matrix $X$ and compute the base output $Y=WX$ for all samples at once.
2. Let $I_i$ be the column indices of adapter $i$, and compute the update $B_i(A_i X_{I_i})$.
3. Add each group of updates to the matching columns of $Y$. If the implementation reorders requests, restore the original order before output.

## Conditions

The base weights and input dimensions must be compatible. When requests are spread over many adapters, the small matrix operations, memory access and scheduling of each adapter can add overhead. Verify the output of each sample and the end-to-end latency separately. Matching outputs do not replace a latency measurement.

## Related

- [[Weight merging for low-rank updates]] gives the algebraic condition for merging a single adapter into the base layer.
