---
type: lemma
title: "The determinant idele on a conjugate set of finite places"
status: draft
source:
  kind: note
depends_on: []
uses_definitions: [grh_det_on_2, grh_cut_gl]
tags: [lean, lean-source-deps, grh-lean, native]
formal:
  system: lean4
  decl: "detOn_star"
  module: "Lib.Weil.DualPair.PairSumNegation"
  repo: "https://github.com/lsernau/grh-lean"
  rev: "72fead102f663d5c7a407964a13dc0cf9d977207"
  file: "Lib/Weil/DualPair/PairSumNegation.lean"
  lines: "28-29"
  statement_hash: "22310ff16b68"
  proof_hash: "582933ad6ab4"
---

## Statement

Let $`E`$ be a CM number field, let $`n`$ be a finite index set, and let $`A\subseteq\Sigma_f`$ be any set of finite places of $`E`$. Write $`\star`$ for the involutions induced by CM conjugation and set $`A^\star=\{v\in\Sigma_f:v^\star\in A\}`$. For every $`g\in G_f(E,n)`$, the group of invertible $`n\times n`$ matrices over the finite adeles $`\mathbb A_{E,f}`$ satisfying $`g^{\mathrm H}g=I`$, one has the following equality in the full idele group $`\mathbb A_E^\times`$:

```math
\det_{A^\star}(g)=\star\!\left(\det_A(g)^{-1}\right).
```

Here $`g^{\mathrm H}`$ denotes conjugate transpose, and $`\det_S(g)`$ is the [determinant idele supported](../definitions/grh_det_on_2.md) on $`S`$, whose component is $`\det(g_v)`$ at each finite place $`v\in S`$ and $`1`$ at every other place.

## Proof

Compare components. At the infinite places both sides are $`1`$. At a finite place $`v`$, the involution of $`\mathbb A_{E,f}`$ sends the component at $`v^\star`$ to the component at $`v`$, so the relation $`g^{\mathrm H}=g^{-1}`$ gives $`\det(g_v)=\star\bigl(\det(g_{v^\star})^{-1}\bigr)`$; hence both sides have component $`\det(g_v)`$ when $`v^\star\in A`$, that is when $`v\in A^\star`$, and component $`1`$ otherwise.

## Formalization

[Pinned Lean declaration](https://github.com/lsernau/grh-lean/blob/72fead102f663d5c7a407964a13dc0cf9d977207/grh-compact/src/Lib/Weil/DualPair/PairSumNegation.lean#L28-L29)

```lean
lemma detOn_star : detOn (star ⁻¹' A) g.1 = star (detOn A g.1)⁻¹ := by
  ext <;> simp [detOn, cutGL, star_idem, ← det_conjTranspose, inv_eq_left_inv g.2]
```
