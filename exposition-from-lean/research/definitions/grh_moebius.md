---
type: definition
title: "The Möbius function for the Hall induction product"
status: draft
depends_on: [grh_hall]
tags: [lean, lean-source-deps, grh-lean, native]
formal:
  system: lean4
  decl: "Hall.moebius"
  module: "Lib.LocalGL.Green.MackeyFormula"
  repo: "https://github.com/lsernau/grh-lean"
  rev: "72fead102f663d5c7a407964a13dc0cf9d977207"
  file: "Lib/LocalGL/Green/MackeyFormula.lean"
  lines: "210-210"
  statement_hash: "63398deb715c"
  proof_hash: "2fc3a330a2f8"
---

## Statement

Let $`k`$ be a finite field. Write $`[g]`$ for the similarity class of an endomorphism $`g`$ of a finite-dimensional $`k`$-vector space $`V`$. The ring $`\mathrm{Hall}(k)`$ consists of [complex-valued functions](grh_hall.md) on these classes in all dimensions, including dimension zero. Its induction product is
```math
(F*H)([g])=\sum_{\substack{W\le V\\g(W)\subseteq W}}F([g|_W])\,H([\bar g_{V/W}]),
```
where $`\bar g_{V/W}`$ is induced by $`g`$ on $`V/W`$. Let $`\mathbf 1`$ be the function with value $`1`$ on every class. We write $`\mu`$ for the ring inverse of $`\mathbf 1`$ for this product, the Möbius function of the induction product. Its value at $`[g]`$ is the Möbius function $`\mu_{L_g}(0,V)`$ of the finite lattice $`L_g`$ of $`g`$-stable subspaces ordered by inclusion. Explicitly, $`\mu_{L_g}(0,0)=1`$ and, for each nonzero $`U\in L_g`$,
```math
\mu_{L_g}(0,U)=-\sum_{\substack{W\in L_g\\W\subsetneq U}}\mu_{L_g}(0,W).
```


## Formalization

[Pinned Lean declaration](https://github.com/lsernau/grh-lean/blob/72fead102f663d5c7a407964a13dc0cf9d977207/grh-compact/src/Lib/LocalGL/Green/MackeyFormula.lean#L210-L210)

```lean
/-- The inverse μ of the constant function 1 for the induction product; μ(g) is the Möbius
function μ(0, V) of the lattice of g-stable subspaces of V. -/
abbrev Hall.moebius : Hall k := constOne⁻¹ʳ
```
