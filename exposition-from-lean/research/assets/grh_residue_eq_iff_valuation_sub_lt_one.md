---
type: lemma
title: "Equality of residues in a valuation ring"
status: draft
source:
  kind: note
depends_on: []
uses_definitions: []
tags: [lean, grh-lean, kb-fill]
formal:
  system: lean4
  decl: "residue_eq_iff_valuation_sub_lt_one"
  module: "Lib.Adelic.Adeles.AdeleTopology"
  repo: "https://github.com/lsernau/grh-lean"
  rev: "72fead102f663d5c7a407964a13dc0cf9d977207"
  file: "Lib/Adelic/Adeles/AdeleTopology.lean"
  lines: "19-21"
---

## Statement

Let $`F`$ be a field, let $`\Gamma`$ be a linearly ordered commutative group with zero, and let $`v \colon F \to \Gamma`$ be a valuation with valuation subring $`\mathcal{O}_v`$. For any $`a, b \in \mathcal{O}_v`$, their images in the residue field $`\mathcal{O}_v / \mathfrak{m}_v`$ are equal if and only if $`v(a - b) < 1`$.

## Proof

Two elements $`a, b \in \mathcal{O}_v`$ have the same image in the quotient $`\mathcal{O}_v / \mathfrak{m}_v`$ if and only if $`a - b \in \mathfrak{m}_v`$. By the characterization of the maximal ideal of a valuation subring, $`a - b \in \mathfrak{m}_v`$ holds if and only if $`v(a - b) < 1`$.

## Formalization

[Pinned Lean declaration](https://github.com/lsernau/grh-lean/blob/72fead102f663d5c7a407964a13dc0cf9d977207/grh-compact/src/Lib/Adelic/Adeles/AdeleTopology.lean#L19-L21)

```lean
lemma residue_eq_iff_valuation_sub_lt_one {F Γ} [Field F] [LinearOrderedCommGroupWithZero Γ] {v :
  Valuation F Γ} {a b : v.valuationSubring} :
  residue _ a = residue _ b ↔ v (a - b) < 1 := Ideal.Quotient.eq.trans v.mem_maximalIdeal_iff
```
