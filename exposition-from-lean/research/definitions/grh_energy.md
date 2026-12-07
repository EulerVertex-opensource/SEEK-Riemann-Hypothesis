---
type: definition
title: "Energy of an amplitude family over a set Ω"
status: draft
depends_on: [grh_unip_covolume, grh_cm_type_2, grh_shape_2, grh_filling_2, grh_filling_classes, grh_g_res]
tags: [lean, lean-source-deps, grh-lean, grh-batch1]
formal:
  system: lean4
  decl: "Filling.energy"
  module: "New.Filling.SchurTest"
  repo: "https://github.com/lsernau/grh-lean"
  rev: "72fead102f663d5c7a407964a13dc0cf9d977207"
  file: "New/Filling/SchurTest.lean"
  lines: "20-20"
  statement_hash: "eb71e6a66be6"
  proof_hash: "c06889bf9758"
uses_definitions: []
---

## Statement

The energy of an amplitude family $`A`$ on a set $`\Omega`$ is the sum, over all pairs of classes $`(c,c')`$ and all $`s\in\Omega`$, of $`\|A(c,s,c')\|^2`$ divided by the square of the unipotent covolume.

**Scope and conventions.** Let $`E`$ be a [CM number field with a chosen complex embedding for each infinite place](grh_cm_type_2.md), $`\mathfrak s`$ a [shape](grh_shape_2.md), and $`S`$ a [filling datum](grh_filling_2.md) over $`E`$ of shape $`\mathfrak s`$. Let $`V`$ be a normed abelian group. Write $`\mathcal C_S`$ for the [set of classes](grh_filling_classes.md) of $`S`$ and $`\mathsf G_S`$ for its [residue group](grh_g_res.md). Let $`A:\mathcal C_S\to \mathsf G_S\to\mathcal C_S\to V`$ and $`\Omega\subseteq \mathsf G_S`$. The sums over $`c,c'`$ and over $`s`$ with $`s\in\Omega`$ are finite sums, since $`\mathcal C_S`$ and $`\mathsf G_S`$ are finite. The definition adds no further hypotheses. Write $`d_{\mathrm{unip}}(S)`$ for the [unipotent covolume](grh_unip_covolume.md) of $`S`$, a real number. The norm on $`V`$ is real-valued, so $`\|\cdot\|^2`$ and the division are in $`\mathbb R`$. Division by $`0`$ is taken to give $`0`$, so the value is $`0`$ when $`d_{\mathrm{unip}}(S)=0`$.

**Definition.** We write $`\mathcal E_S(A,\Omega)`$ for the energy

```math
\mathcal E_S(A,\Omega)=\sum_{c\in\mathcal C_S}\ \sum_{c'\in\mathcal C_S}\ \sum_{s\in \mathsf G_S,\ s\in\Omega}\frac{\|A(c,s,c')\|^{2}}{d_{\mathrm{unip}}(S)^{2}}\in\mathbb R.
```

The division is inside the innermost sum. By linearity this equals $`d_{\mathrm{unip}}(S)^{-2}\sum_{c,c',s}\|A(c,s,c')\|^2`$.


## Formalization

[Pinned Lean declaration](https://github.com/lsernau/grh-lean/blob/72fead102f663d5c7a407964a13dc0cf9d977207/grh-compact/src/New/Filling/SchurTest.lean#L20-L20)

```lean
noncomputable def energy := ∑ c, ∑ c', ∑ s with s ∈ Ω, ‖A c s c'‖ ^ 2 / S.unipCovolume ^ 2
```
