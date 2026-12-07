---
type: lemma
title: "Inner product of two finite dyadic sums"
status: draft
source:
  kind: note
depends_on: []
uses_definitions: [grh_dyad_sum]
tags: [lean, lean-source-deps, grh-lean, grh-batch1]
formal:
  system: lean4
  decl: "inner_dyadSum"
  module: "New.Heights.OneDeterminant"
  repo: "https://github.com/lsernau/grh-lean"
  rev: "72fead102f663d5c7a407964a13dc0cf9d977207"
  file: "New/Heights/OneDeterminant.lean"
  lines: "60-62"
  statement_hash: "6aa781288ec9"
  proof_hash: "dbbd1c4add04"
---

## Statement

Let $`H`$ be a complex inner product space, let $`m,n,l`$ be finite index types, and let $`b=(b_i)_{i\in m}`$ be an orthonormal basis of $`H`$. Inner products are conjugate-linear in the first argument and linear in the second. For $`h\in H`$, define $`c_b(h)=(\langle h,b_i\rangle)_{i\in m}\in\mathbb C^m`$, where $`\mathbb C^m`$ has its Euclidean inner product. For any finite family $`a:I\to H`$, the [dyadic sum](../definitions/grh_dyad_sum.md) is
```math
\mathsf D_b(a)=\sum_{t\in I}c_b(a_t)\otimes a_t\in\mathbb C^m\otimes_{\mathbb C}H,
```
with the tensor-product inner product. Then, for every $`v:n\to H`$ and every $`w:l\to H`$,
```math
\langle \mathsf D_b(v),\mathsf D_b(w)\rangle_{\mathbb C}
=\sum_{x\in n}\sum_{y\in l}|\langle w_y,v_x\rangle_{\mathbb C}|^2.
```
The real numbers on the right are viewed as complex numbers. Empty index types are allowed.

## Proof

For any $`p,q\in H`$, the Euclidean inner product and conjugate symmetry give
```math
\begin{aligned}
\langle c_b(p),c_b(q)\rangle
&=\sum_{i\in m}\overline{\langle p,b_i\rangle}\,\langle q,b_i\rangle\\
&=\sum_{i\in m}\langle q,b_i\rangle\langle b_i,p\rangle
=\langle q,p\rangle.
\end{aligned}
```
The last equality is Parseval's identity in the orthonormal basis $`b`$, applied to $`q,p`$.

The tensor-product inner product satisfies
```math
\langle a\otimes p,d\otimes q\rangle
=\langle a,d\rangle\langle p,q\rangle\qquad(a,d\in\mathbb C^m,\ p,q\in H).
```
Consequently, expanding both finite sums using additivity in each argument yields
```math
\begin{aligned}
\langle \mathsf D_b(v),\mathsf D_b(w)\rangle
&=\sum_{x\in n}\sum_{y\in l}
\langle c_b(v_x),c_b(w_y)\rangle\langle v_x,w_y\rangle\\
&=\sum_{x\in n}\sum_{y\in l}
\langle w_y,v_x\rangle\overline{\langle w_y,v_x\rangle}\\
&=\sum_{x\in n}\sum_{y\in l}|\langle w_y,v_x\rangle|^2.
\end{aligned}
```
Here the second equality uses the coordinate identity above and conjugate symmetry; the last uses $`z\overline z=|z|^2`$. These finite-sum identities also cover empty index types.


## Formalization

[Pinned Lean declaration](https://github.com/lsernau/grh-lean/blob/72fead102f663d5c7a407964a13dc0cf9d977207/grh-compact/src/New/Heights/OneDeterminant.lean#L60-L62)

```lean
@[simp] lemma inner_dyadSum {l} [Fintype l] (v : n → H) (w : l → H) : ⟪dyadSum b v, dyadSum b w⟫_ℂ =
  ∑ x, ∑ y, ‖⟪w y, v x⟫_ℂ‖ ^ 2 := by simp [dyadSum, ← mul_conj', inner, b.sum_inner_mul_inner,
  @sum_comm n]
```
