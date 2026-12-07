---
type: definition
title: "Green’s cuspidal class function"
status: draft
depends_on: [grh_brauer_lift, grh_hall, grh_moebius]
tags: [lean, lean-source-deps, grh-lean, native]
formal:
  system: lean4
  decl: "Hall.greenCuspidal"
  module: "Lib.LocalGL.Green.MackeyFormula"
  repo: "https://github.com/lsernau/grh-lean"
  rev: "72fead102f663d5c7a407964a13dc0cf9d977207"
  file: "Lib/LocalGL/Green/MackeyFormula.lean"
  lines: "237-237"
  statement_hash: "ab29ac67532f"
  proof_hash: "fb51c3cebdb9"
uses_definitions: []
---

## Statement

Let $`k`$ be a finite field, let $`K`$ be a field equipped with a $`k`$-algebra structure, and let $`\eta\colon K\to\mathbb C`$ be any function. Write $`\mathrm{Hall}(k)`$ for the [space of complex-valued functions](grh_hall.md) on similarity classes of $`k`$-linear endomorphisms of finite-dimensional $`k`$-vector spaces, including dimension zero. Write $`F(g)`$ for evaluation on the similarity class of $`g`$.

For an endomorphism $`g`$ of $`V`$, let $`\beta_\eta(g)`$ be the [Brauer lift](grh_brauer_lift.md), the sum of $`\eta(\lambda)`$ over the roots $`\lambda`$ in $`K`$ of the characteristic polynomial of $`g`$ after mapping its coefficients from $`k`$ to $`K`$. Count roots with multiplicity and take the empty sum to be zero. Let $`\mathbf 1`$ be the class function with value $`1`$ in every dimension. Let $`\mu`$ be its inverse for the induction product $`*`$ (the [Hall Möbius function](grh_moebius.md)), whose value $`\mu(g)`$ is the Möbius function from $`0`$ to $`V`$ in the lattice of $`g`$-stable subspaces. The induction product is

```math
(F*H)(g)=\sum_{\substack{W\le V\\g(W)\subseteq W}} F(g|_W)\,H(\bar g_{V/W}),
```

where $`\bar g_{V/W}`$ is the endomorphism induced by $`g`$ on $`V/W`$. The sum is finite because $`k`$ is finite. We write $`C_\eta\in\mathrm{Hall}(k)`$ for Green's cuspidal class function, defined by

```math
C_\eta=(\beta_\eta\cdot\mu)*\mathbf 1,
\qquad
C_\eta(g)=\sum_{\substack{W\le V\\g(W)\subseteq W}}\beta_\eta(g|_W)\,\mu(g|_W),
```

where $`\cdot`$ denotes pointwise multiplication. In dimension zero the characteristic polynomial is $`1`$, so $`C_\eta`$ has value zero on that class.


## Formalization

[Pinned Lean declaration](https://github.com/lsernau/grh-lean/blob/72fead102f663d5c7a407964a13dc0cf9d977207/grh-compact/src/Lib/LocalGL/Green/MackeyFormula.lean#L237-L237)

```lean
/-- The class function C_η = (β_η·μ) ∗ 𝟙: the pointwise product of the eigenvalue sum β_η with
the inverse μ of 𝟙, multiplied in the induction product by the constant function 𝟙. -/
def Hall.greenCuspidal := (brauerLift k η).mulMu * constOne
```
