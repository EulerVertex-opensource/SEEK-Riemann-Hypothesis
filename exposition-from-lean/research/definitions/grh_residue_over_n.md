---
type: definition
title: "Finite adele of local residue representatives divided by $N$, extended by zero"
status: draft
depends_on: []
uses_definitions: [grh_fin_place, grh_formalization_conventions]
tags: [lean, lean-source-deps, grh-lean, native]
formal:
  system: lean4
  decl: "residueOverN"
  module: "New.Seesaw.NamesAtSplitLevel"
  repo: "https://github.com/lsernau/grh-lean"
  rev: "72fead102f663d5c7a407964a13dc0cf9d977207"
  file: "New/Seesaw/NamesAtSplitLevel.lean"
  lines: "33-34"
  statement_hash: "13fdb84ba214"
  proof_hash: "d6cee95a1960"
---

## Statement

Let $`E`$ be a number field, $`P`$ a finite set of finite places of $`E`$ (nonzero primes of the ring of integers), and $`N`$ any natural number; $`N`$ need not be prime or positive. For each $`w\in P`$, let $`E_w`$ be the completion of $`E`$ at $`w`$. Let $`y\colon P\to\mathbb Z/N\mathbb Z`$. For $`N>0`$, let $`\widetilde y_w\in\{0,\ldots,N-1\}`$ be the unique representative of $`y(w)`$ at each $`w\in P`$. The associated finite adele $`a(y)\in\mathbb A_{E,f}`$ is

```math
a(y)=s_P\Bigl(\bigl(\widetilde y_w/N\bigr)_{w\in P}\Bigr),
```

where $`\widetilde y_w`$ and $`N`$ are viewed in $`E_w`$ and the division is field division in $`E_w`$. Here $`s_P`$ is the extension by zero: it sends a family $`(x_w)_{w\in P}`$ to the finite adele with component $`x_w`$ at $`w\in P`$ and $`0`$ at every finite place outside $`P`$.

For $`N=0`$, set $`a(y)=0`$. At each $`w\in P`$, the denominator maps to zero in $`E_w`$, so dividing the natural-number value of $`y(w)`$ by it gives zero by items 12 and 2 of the [total-function conventions](../definitions/grh_formalization_conventions.md). The remaining components are zero by extension.


## Formalization

[Pinned Lean declaration](https://github.com/lsernau/grh-lean/blob/72fead102f663d5c7a407964a13dc0cf9d977207/grh-compact/src/New/Seesaw/NamesAtSplitLevel.lean#L33-L34)

```lean
/-- For y in (ℤ/N)^P, the finite adele with component ỹ_w/N at w in P, ỹ_w the least
non-negative representative, and 0 at the other places. -/
def residueOverN {E : Type} [Field E] [NumberField E] {P : Finset (FinPlace E)} {N : ℕ}
    (y : P → ZMod N) := adeleOfLocal P fun w ↦ (y w).val / N
```
