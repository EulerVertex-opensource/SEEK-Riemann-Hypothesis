---
type: definition
title: "Brauer Lift on Similarity Classes of Endomorphisms"
status: draft
depends_on: [grh_hall]
tags: [lean, lean-source-deps, grh-lean, native]
formal:
  system: lean4
  decl: "Hall.brauerLift"
  module: "Lib.LocalGL.Green.MackeyFormula"
  repo: "https://github.com/lsernau/grh-lean"
  rev: "72fead102f663d5c7a407964a13dc0cf9d977207"
  file: "Lib/LocalGL/Green/MackeyFormula.lean"
  lines: "233-233"
  statement_hash: "2804c47ca2be"
  proof_hash: "82eca356c814"
---

## Statement

Let $`k`$ and $`K`$ be fields, equip $`K`$ with a $`k`$-algebra structure, and let $`\eta\colon K\to\mathbb C`$ be any function. We write $`\beta_\eta`$ for the Brauer lift of $`\eta`$, an element of $`\mathrm{Hall}(k)`$, the [space of complex-valued functions](grh_hall.md) on similarity classes of $`k`$-linear endomorphisms of $`k^n`$ for all $`n\in\mathbb N`$, including $`n=0`$. Two endomorphisms represent the same class when a $`k`$-linear isomorphism conjugates one to the other.

For a class $`c`$, let $`p_c\in k[X]`$ be the characteristic polynomial of any representative. Let $`R_K(p_c)`$ be the multiset of roots in $`K`$ of the polynomial obtained by mapping the coefficients of $`p_c`$ into $`K`$ via the given $`k`$-algebra map. The defining formula is

```math
\beta_\eta(c)=\sum_{\lambda\in R_K(p_c)}\eta(\lambda).
```

Each root contributes once per occurrence in the multiset, including a root at zero if present. An empty multiset gives the value $`0`$, in particular for the class in dimension zero. The formula applies whether or not the characteristic polynomial splits over $`K`$.


## Formalization

[Pinned Lean declaration](https://github.com/lsernau/grh-lean/blob/72fead102f663d5c7a407964a13dc0cf9d977207/grh-compact/src/Lib/LocalGL/Green/MackeyFormula.lean#L233-L233)

```lean
/-- The class function β_η sending an endomorphism to the sum of η over the roots in K of its
characteristic polynomial, counted with multiplicity. -/
@[simp] def Hall.brauerLift : Hall k := (·.charpoly.aroots K |>.map η |>.sum)
```
