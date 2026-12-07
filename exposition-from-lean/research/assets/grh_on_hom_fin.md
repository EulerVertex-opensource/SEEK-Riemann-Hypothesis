---
type: lemma
title: "The adelic Hom action sends finite inputs to a finite element"
status: draft
source:
  kind: note
depends_on: [grh_on_hom_eq]
uses_definitions: [grh_hom_signs]
tags: [lean, lean-source-deps, grh-lean, native]
formal:
  system: lean4
  decl: "G.onHom_fin"
  module: "Lib.Weil.DualPair.PairSplitting"
  repo: "https://github.com/lsernau/grh-lean"
  rev: "72fead102f663d5c7a407964a13dc0cf9d977207"
  file: "Lib/Weil/DualPair/PairSplitting.lean"
  lines: "116-117"
  statement_hash: "859dd55a9659"
  proof_hash: "f28153e962f2"
---

## Statement

Let $`E`$ be a CM number field, let $`n_1`$ and $`n'`$ be finite index sets, and let $`s_1\colon n_1\to\mathbb Z^\times`$ and $`s'\colon n'\to\mathbb Z^\times`$ be sign functions. For a sign function $`s`$ on an index set $`I`$, write $`G(E,s)=G_\infty(E,s)\times G_f(E,I)`$. Here $`G_\infty(E,s)`$ is the product over the infinite places of $`E`$ of the complex unitary group of $`\mathrm{diag}(s)`$, and $`G_f(E,I)`$ is the group of invertible $`I\times I`$ matrices $`a`$ over the finite adeles of $`E`$ satisfying $`a^*a=1`$, with $`*`$ the conjugate transpose for the involution induced by CM conjugation.

Let $`s'\otimes s_1`$ be the [product sign vector](../definitions/grh_hom_signs.md), $`(s'\otimes s_1)(i,j)=s'(i)s_1(j)`$ on $`n'\times n_1`$. Let $`\rho_{\mathrm{Hom}}\colon G(E,s_1)\times G(E,s')\to G(E,s'\otimes s_1)`$ be the homomorphism induced by the action $`(a,b)\colon X\mapsto bXa^{-1}`$ on $`n'\times n_1`$ adelic matrices. For every $`g\in G_f(E,n_1)`$ and every $`h\in G_f(E,n')`$, set $`k=\rho_{\mathrm{Hom}}((1,g),(1,h))`$. Then, writing $`k_2`$ for its finite component,

```math
k=(1,k_2).
```

## Proof

By the componentwise description of $`\rho_{\mathrm{Hom}}`$, its archimedean component at each infinite place is the Kronecker pair homomorphism for the signs $`s',s_1`$ applied to the archimedean components of the inputs, which are identities here. A group homomorphism sends the identity to the identity, so every archimedean component of $`k`$ is $`1`$ and $`k=(1,k_2)`$.

## Formalization

[Pinned Lean declaration](https://github.com/lsernau/grh-lean/blob/72fead102f663d5c7a407964a13dc0cf9d977207/grh-compact/src/Lib/Weil/DualPair/PairSplitting.lean#L116-L117)

```lean
lemma G.onHom_fin g h : let k : G E (homSigns s₁ s') := onHom ((1, g), 1, h); k = (1, k.2) := by
  simp [onHom_eq]; rfl
```
