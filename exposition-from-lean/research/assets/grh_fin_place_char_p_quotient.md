---
type: lemma
title: "Characteristic of the residue quotient $\\mathcal{O}_F / w$ at a finite place above $p$"
status: draft
source:
  kind: note
depends_on: []
uses_definitions: [grh_fin_place]
tags: [lean, grh-lean, kb-fill]
formal:
  system: lean4
  decl: "FinPlace.charP_quotient"
  module: "Lib.General.NumberTheory.QuadFieldSplitting"
  repo: "https://github.com/lsernau/grh-lean"
  rev: "72fead102f663d5c7a407964a13dc0cf9d977207"
  file: "Lib/General/NumberTheory/QuadFieldSplitting.lean"
  lines: "21-22"
---

## Statement

Let $`F`$ be a number field, $`p`$ a prime, and $`w`$ a [finite place](../definitions/grh_fin_place.md) of $`F`$ such that $`(p : \mathcal{O}_F) \in w`$, where $`(p : \mathcal{O}_F)`$ denotes the canonical image of $`p`$ in $`\mathcal{O}_F`$. Then the quotient field $`\mathcal{O}_F / w`$ has characteristic $`p`$.

## Proof

Because $`(p : \mathcal{O}_F) \in w`$, the image of $`p`$ in the quotient field $`\mathcal{O}_F / w`$ is $`0`$ (`Ideal.Quotient.eq_zero_iff_mem`). Since $`\mathcal{O}_F / w`$ is a field (hence nontrivial) and $`p`$ is prime, it follows that $`\mathrm{char}(\mathcal{O}_F / w) = p`$ (`CharP.of_eq_zero`).

## Formalization

[Pinned Lean declaration](https://github.com/lsernau/grh-lean/blob/72fead102f663d5c7a407964a13dc0cf9d977207/grh-compact/src/Lib/General/NumberTheory/QuadFieldSplitting.lean#L21-L22)

```lean
lemma FinPlace.charP_quotient (h : ↑p ∈ w.1) : CharP (_ ⧸ w.1) p :=
  .of_eq_zero hp.1 (eq_zero_iff_mem.2 h)
```
