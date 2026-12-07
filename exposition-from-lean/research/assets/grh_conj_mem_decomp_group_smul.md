---
type: lemma
title: "Conjugation carries decomposition group elements to the translated valuation subring"
status: draft
source:
  kind: note
depends_on: []
uses_definitions: [grh_decomp_group]
tags: [lean, grh-lean, kb-fill]
formal:
  system: lean4
  decl: "conj_mem_decompGroup_smul"
  module: "Lib.ClassField.Places.GaloisDefs"
  repo: "https://github.com/lsernau/grh-lean"
  rev: "72fead102f663d5c7a407964a13dc0cf9d977207"
  file: "Lib/ClassField/Places/GaloisDefs.lean"
  lines: "90-91"
---

## Statement

Let $`\Gamma`$ act on a field $`\Omega`$ by ring automorphisms, let $`A`$ be a valuation subring of $`\Omega`$, and let $`\sigma, g \in \Gamma`$. If $`\sigma \in`$ $`\mathrm{decompGroup}(\Gamma, A)`$ [↗](../definitions/grh_decomp_group.md), then $`g \sigma g^{-1} \in \mathrm{decompGroup}(\Gamma, g \cdot A)`$.

## Proof

Since the decomposition group of $`A`$ is its stabilizer in $`\Gamma`$, $`\sigma \cdot A = A`$ implies $`(g \sigma g^{-1}) \cdot (g \cdot A) = g \cdot (\sigma \cdot A) = g \cdot A`$.

## Formalization

[Pinned Lean declaration](https://github.com/lsernau/grh-lean/blob/72fead102f663d5c7a407964a13dc0cf9d977207/grh-compact/src/Lib/ClassField/Places/GaloisDefs.lean#L90-L91)

```lean
lemma conj_mem_decompGroup_smul : σ ∈ decompGroup Γ A →
  g * σ * g⁻¹ ∈ decompGroup Γ (g • A) := by simp_all [mul_smul]
```
