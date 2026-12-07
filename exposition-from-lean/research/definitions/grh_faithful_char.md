---
type: definition
title: "Choice of a multiplicative character, injective when possible"
status: draft
depends_on: []
tags: [lean, lean-source-deps, grh-lean, native]
formal:
  system: lean4
  decl: "faithfulChar"
  module: "Lib.LocalGL.Green.FrobeniusOrbits"
  repo: "https://github.com/lsernau/grh-lean"
  rev: "72fead102f663d5c7a407964a13dc0cf9d977207"
  file: "Lib/LocalGL/Green/FrobeniusOrbits.lean"
  lines: "25-25"
  statement_hash: "e7764828ae3f"
  proof_hash: "52e7107bf5db"
---

## Statement

Let $`k`$ be any field and let $`\overline{k}`$ be an algebraic closure of $`k`$. We write $`\omega_k`$ for the multiplicative character of $`\overline{k}`$ with values in $`\mathbb C`$ defined by

```math
\omega_k=\varepsilon_{\chi}\bigl(\forall x,y\in\overline{k},\ \chi(x)=\chi(y)\implies x=y\bigr),
```

where $`\chi`$ ranges over the multiplicative characters $`\overline{k}\to\mathbb C`$. Here $`\varepsilon`$ chooses a multiplicative character satisfying the displayed injectivity condition if one exists, and an arbitrary multiplicative character of $`\overline{k}`$ otherwise.


## Formalization

[Pinned Lean declaration](https://github.com/lsernau/grh-lean/blob/72fead102f663d5c7a407964a13dc0cf9d977207/grh-compact/src/Lib/LocalGL/Green/FrobeniusOrbits.lean#L25-L25)

```lean
/-- A chosen injective multiplicative character from the algebraic closure of k to ℂ (arbitrary
if there is none). -/
def faithfulChar k [Field k] : MulChar (AlgebraicClosure k) ℂ := epsilon (Injective ·)
```
