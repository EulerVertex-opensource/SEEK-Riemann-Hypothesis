---
type: definition
title: "Block triangular average on similarity classes"
status: draft
depends_on: [grh_hall, grh_fin_mean]
tags: [lean, lean-source-deps, grh-lean, native]
formal:
  system: lean4
  decl: "Hall.blockAverage"
  module: "Lib.LocalGL.Green.MackeyFormula"
  repo: "https://github.com/lsernau/grh-lean"
  rev: "72fead102f663d5c7a407964a13dc0cf9d977207"
  file: "Lib/LocalGL/Green/MackeyFormula.lean"
  lines: "205-206"
  statement_hash: "b5cda1d5e1da"
  proof_hash: "0d3cbfe335a8"
---

## Statement

Let $`k`$ be a field. Let $`\mathrm{Sim}(k)`$ be the set of similarity classes of endomorphisms of $`k^n`$ for all $`n\in\mathbb N`$, where similarity is conjugacy by a $`k`$-linear isomorphism. Let $`\mathrm{Hall}(k)`$ be the [space of all functions](grh_hall.md) $`\mathrm{Sim}(k)\to\mathbb C`$.

For $`F\in\mathrm{Hall}(k)`$, we write $`\mathrm{Av}F`$ for the block average of $`F`$: it maps each $`\alpha\in\mathrm{Sim}(k)`$ to a function $`\mathrm{Av}F(\alpha,\cdot\,)`$ in $`\mathrm{Hall}(k)`$. To evaluate that function at $`\beta\in\mathrm{Sim}(k)`$, take fixed representatives $`a\colon V\to V`$ of $`\alpha`$ and $`b\colon W\to W`$ of $`\beta`$, where $`V=k^m`$ and $`W=k^n`$. For each $`x\in X=\mathrm{Hom}_k(W,V)`$, define the block triangular endomorphism $`T_x\colon W\times V\to W\times V`$ by

```math
T_x(w,v)=(b(w),x(w)+a(v)).
```

Write $`[T_x]`$ for the similarity class obtained by expressing $`T_x`$ in a basis of $`W\times V`$. When $`X`$ is finite, the defining value is

```math
\mathrm{Av}F(\alpha,\beta)
=\frac{1}{|X|}\sum_{x\in X}F([T_x]).
```

When $`X`$ is infinite, the defining value is $`0`$, since the cardinality of $`X`$ is then taken to be $`0`$ and complex division by zero is defined to give $`0`$. When $`V`$ or $`W`$ has dimension zero, $`X`$ contains exactly the zero map, so the average has one term.


## Formalization

[Pinned Lean declaration](https://github.com/lsernau/grh-lean/blob/72fead102f663d5c7a407964a13dc0cf9d977207/grh-compact/src/Lib/LocalGL/Green/MackeyFormula.lean#L205-L206)

```lean
/-- For F on similarity classes, the function of two classes a, b averaging F over block upper
triangular endomorphisms with diagonal blocks a, b and arbitrary off-diagonal block. -/
def Hall.blockAverage (F : Hall k) : SimClass k → Hall k :=
  (finMean fun x ↦ F <| simClassOf <| blockTriangularEnd ·.out.2 ·.out.2 x)
```
