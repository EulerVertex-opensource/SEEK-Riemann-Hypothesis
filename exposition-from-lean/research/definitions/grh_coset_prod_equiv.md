---
type: definition
title: "Bijection between the product of a coset space and a subgroup and the group"
status: draft
depends_on: []
tags: [lean, lean-source-deps, grh-lean, native]
formal:
  system: lean4
  decl: "cosetProdEquiv"
  module: "Lib.Adelic.QuotientMeasure.Unimodular"
  repo: "https://github.com/lsernau/grh-lean"
  rev: "72fead102f663d5c7a407964a13dc0cf9d977207"
  file: "Lib/Adelic/QuotientMeasure/Unimodular.lean"
  lines: "61-62"
  statement_hash: "eac8ce64d341"
  proof_hash: "de9a44f54c65"
---

## Statement

Let $`G`$ be a group and $`N\le G`$ a subgroup. Write $`G/N`$ for the set of left cosets, with $`[g]=gN`$, and for $`q\in G/N`$ let $`\tilde q\in G`$ be a fixed representative of $`q`$, so $`[\tilde q]=q`$. We write $`\beta_N\colon (G/N)\times N\to G`$ for the bijection with forward map

```math
\beta_N(q,u)=u\,\tilde q^{-1},
```

where $`u`$ is viewed as an element of $`G`$. Its inverse map is

```math
\beta_N^{-1}(\gamma)=\bigl([\gamma^{-1}],\,\gamma\,\widetilde{[\gamma^{-1}]}\bigr).
```

The second coordinate is taken as an element of $`N`$. Indeed, $`[\gamma^{-1}]=[\widetilde{[\gamma^{-1}]}]`$, and $`[a]=[b]`$ holds exactly when $`a^{-1}b\in N`$. The two inverse laws assert that $`\beta_N^{-1}(\beta_N(q,u))=(q,u)`$ for every $`(q,u)\in(G/N)\times N`$ and that $`\beta_N(\beta_N^{-1}(\gamma))=\gamma`$ for every $`\gamma\in G`$.


## Formalization

[Pinned Lean declaration](https://github.com/lsernau/grh-lean/blob/72fead102f663d5c7a407964a13dc0cf9d977207/grh-compact/src/Lib/Adelic/QuotientMeasure/Unimodular.lean#L61-L62)

```lean
/-- For a subgroup N of G, the bijection (G/N) × N → G sending (q, u) to u times the inverse of
the chosen representative of the coset q. -/
noncomputable abbrev cosetProdEquiv : (G ⧸ N) × N ≃ G := by use fun (q, u) ↦ u * q.out⁻¹,
          fun γ ↦ ⟨↑γ⁻¹, _, QuotientGroup.eq.1 ⟦γ⁻¹⟧.out_eq.symm⟩ <;> aesop_cat
```
