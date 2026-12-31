---
aliases: [LoRA merging, weight merging]
type: concept
tags: [parameter-efficient-fine-tuning, model-deployment]
summary: When a linear layer uses a fixed low-rank update, the update can be added to the weights in advance, so inference needs only one linear transform.
created: 2026-12-31
updated: 2026-12-31
---

# Weight merging for low-rank updates

If the adapter of a linear layer is fixed, its weight update can be added to the original weights at deployment. Let the input $x$ be a column vector and let the original weight $W$ have shape $d_{\mathrm{out}}\times d_{\mathrm{in}}$. The matrix $A$ projects the input to $r$ dimensions and $B$ maps it to the output dimension. A fixed scaling factor is included in $B$. By the distributive law of matrix multiplication,

$$
Wx+B(Ax)=(W+BA)x.
$$

The equation holds because both branches apply a linear transform to the same input. The low rank determines how many parameters the update needs. The distributive law also holds for a full-rank update.

## Conditions

When samples need different updates, the effective merged weight changes as well. If the adapter contains a nonlinearity that depends on the input, it usually cannot be written as one fixed matrix. In deployment, also check precision conversion and rounding errors.

## Related

- [[Batching mixed adapters]] covers the case where requests in one batch cannot share a merged weight.
