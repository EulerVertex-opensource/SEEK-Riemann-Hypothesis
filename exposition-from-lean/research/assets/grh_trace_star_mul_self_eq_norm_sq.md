---
type: lemma
title: "Trace of the conjugate-transpose product equals the squared Frobenius norm"
status: draft
source:
  kind: note
depends_on: [grh_frobenius_norm_sq_eq_sum]
uses_definitions: []
tags: [lean, lean-source-deps, grh-lean, grh-batch1, restored-from-nodes]
formal:
  system: lean4
  decl: "trace_star_mul_self_eq_norm_sq"
  module: "Lib.General.LinearAlgebra.FramedCoefficient"
  repo: "https://github.com/lsernau/grh-lean"
  rev: "72fead102f663d5c7a407964a13dc0cf9d977207"
  file: "Lib/General/LinearAlgebra/FramedCoefficient.lean"
  lines: "24-25"
  statement_hash: "3013fd4b026c"
  proof_hash: "72e8fc8862ba"
---

## Statement

For every finite index type $`n`$ and every matrix $`X\in\mathbb C^{n\times n}`$,
```math
\mathrm{tr}(X^{H}X)=\iota\bigl(\|X\|_F^2\bigr),
```
where $`X^{H}`$ is the conjugate transpose, $`\iota:\mathbb R\hookrightarrow\mathbb C`$ is the canonical embedding, and $`\|X\|_F`$ is the Frobenius norm, satisfying
```math
\|X\|_F^2=\sum_{i\in n}\sum_{j\in n}|X_{ij}|^2.
```
The index type may be empty; all sums then equal zero.

## Proof

By the definitions of trace, matrix multiplication, and conjugate transpose,
```math
\mathrm{tr}(X^{H}X)
=\sum_{i\in n}(X^{H}X)_{ii}
=\sum_{i\in n}\sum_{j\in n}\overline{X_{ji}}X_{ji}.
```
For every complex number $`z`$, multiplication by its conjugate gives $`\overline z z=\iota(|z|^2)`$. Applying this identity to each summand, interchanging the two finite sums, and using preservation of finite sums by the canonical embedding yields
```math
\mathrm{tr}(X^{H}X)
=\sum_{j\in n}\sum_{i\in n}\iota(|X_{ji}|^2)
=\iota\left(\sum_{j\in n}\sum_{i\in n}|X_{ji}|^2\right)
=\iota\bigl(\|X\|_F^2\bigr).
```
The last equality follows from the [formula for the squared Frobenius norm as a sum of squared entry norms](grh_frobenius_norm_sq_eq_sum.md), with its bound indices renamed. These finite-sum identities also apply when $`n`$ is empty.


## Formalization

[Pinned Lean declaration](https://github.com/lsernau/grh-lean/blob/72fead102f663d5c7a407964a13dc0cf9d977207/grh-compact/src/Lib/General/LinearAlgebra/FramedCoefficient.lean#L24-L25)

```lean
lemma trace_star_mul_self_eq_norm_sq : (Xᴴ * X).trace = ↑(‖X‖ ^ 2) :=
  sum_comm.trans (by simp [frobenius_norm_sq_eq_sum, conj_mul'])
```
