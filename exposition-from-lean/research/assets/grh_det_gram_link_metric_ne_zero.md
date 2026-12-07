---
type: lemma
title: "Nonvanishing of the Gram determinant for the link metric"
status: draft
source:
  kind: note
depends_on: [grh_link_metric_pos_def]
uses_definitions: [grh_link_metric, grh_filling_2]
tags: [lean, lean-source-deps, grh-lean, native]
formal:
  system: lean4
  decl: "Filling.det_gram_linkMetric_ne_zero"
  module: "New.Filling.BoxPartition"
  repo: "https://github.com/lsernau/grh-lean"
  rev: "72fead102f663d5c7a407964a13dc0cf9d977207"
  file: "New/Filling/BoxPartition.lean"
  lines: "115-118"
  statement_hash: "12e3372ef731"
  proof_hash: "b9bae10771fc"
---

## Statement

Let $`E`$ be a CM number field equipped with a chosen complex embedding $`\Phi_w:E\hookrightarrow\mathbb C`$ inducing each infinite place $`w`$. Let $`\mathfrak s`$ be a shape with finite index set $`\kappa`$, let $`\tau`$ be a finite index set, and let $`S`$ be a [filling datum](../definitions/grh_filling_2.md) over $`E`$ of shape $`\mathfrak s`$. Write $`J=\kappa\sqcup\{z\}`$ for the middle index set and $`I=J\sqcup J`$ for two copies of it. For any matrix $`v\in E^{I\times\tau}`$, if there exists $`A\in E^{\tau\times I}`$ with $`Av=1_\tau`$, then

```math
\det(v^*Q_1v)\ne 0
```

in $`E`$, where $`v^*`$ is the conjugate transpose for the CM involution and $`Q_1`$ is the [link metric](../definitions/grh_link_metric.md). Explicitly, with $`N`$ the prime of $`S`$, let $`T`$ be the diagonal matrix on $`J`$ with entries $`1`$ on $`\kappa`$ and $`-N`$ at $`z`$, and let $`L`$ be the two-row block diagonal matrix with the $`z`$-row of $`T`$ in each diagonal block. Then $`Q_1=\tfrac12\mathrm{diag}(T,T)+N^{-1}L^*L`$, with $`N`$ viewed in $`E`$. The set $`\tau`$ may be empty, in which case the determinant is $`1`$.

## Proof

Choose a left inverse $`A`$ of $`v`$ and an infinite place $`w`$ of $`E`$. Such a place exists because a number field has a complex embedding. Write $`B_w`$ for the matrix obtained by applying $`\Phi_w`$ entrywise to any matrix $`B`$ over $`E`$. Entrywise application of a ring homomorphism preserves matrix products and identities, so $`A_wv_w=1_\tau`$. Consequently, if $`x\in\mathbb C^\tau`$ is nonzero, then $`v_wx\ne 0`$, since applying $`A_w`$ to $`v_wx`$ recovers $`x`$.

By [the positive definiteness of the link metric at every infinite place](grh_link_metric_pos_def.md), $`(Q_1)_w`$ is Hermitian positive definite. Thus $`v_w^*(Q_1)_wv_w`$ is Hermitian, and for each nonzero $`x\in\mathbb C^\tau`$,

```math
x^*\bigl(v_w^*(Q_1)_wv_w\bigr)x=(v_wx)^*(Q_1)_w(v_wx)>0.
```

The complex Gram matrix is therefore positive definite, so its determinant is positive and hence nonzero. This also holds when $`\tau`$ is empty, by the empty determinant convention. Let $`E^+`$ be the maximal totally real subfield of $`E`$. Complex conjugation fixes $`\Phi_w(E^+)`$ pointwise and changes $`\Phi_w`$, since $`E`$ has no real embedding. As $`E/E^+`$ is quadratic, the other embedding extending $`\Phi_w|_{E^+}`$ is obtained by composing $`\Phi_w`$ with the CM involution. Thus $`\overline{\Phi_w(a)}=\Phi_w(\bar a)`$ for every $`a\in E`$, giving $`(v^*)_w=v_w^*`$ entrywise. Since $`\Phi_w`$ also preserves matrix products and determinants, we obtain

```math
\Phi_w\bigl(\det(v^*Q_1v)\bigr)=\det\bigl(v_w^*(Q_1)_wv_w\bigr).
```

The right-hand side is nonzero. Since $`\Phi_w`$ sends zero to zero, the determinant on the left before applying $`\Phi_w`$ is nonzero in $`E`$.


## Formalization

[Pinned Lean declaration](https://github.com/lsernau/grh-lean/blob/72fead102f663d5c7a407964a13dc0cf9d977207/grh-compact/src/New/Filling/BoxPartition.lean#L115-L118)

```lean
lemma det_gram_linkMetric_ne_zero [Fintype τ] : HasLeftInv v → (vᴴ * S.linkMetric * v).det ≠ 0
  | ⟨_, h⟩ => by apply_fun Φ ofNonempty; simpa [RingHom.map_det, map_conjTranspose] using
    ((linkMetric_posDef _).conjTranspose_mul_mul_same
    (HasLeftInv.mulVec_injective ⟨_, by simpa using congr(Matrix.map $h (Φ _))⟩)).det_pos.ne'
```
