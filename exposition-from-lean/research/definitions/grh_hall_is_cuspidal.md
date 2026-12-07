---
type: definition
title: "Cuspidality of a Function on Similarity Classes"
status: draft
depends_on: [grh_hall, grh_block_average]
tags: [lean, lean-source-deps, grh-lean, native]
formal:
  system: lean4
  decl: "Hall.IsCuspidal"
  module: "Lib.LocalGL.Green.MackeyFormula"
  repo: "https://github.com/lsernau/grh-lean"
  rev: "72fead102f663d5c7a407964a13dc0cf9d977207"
  file: "Lib/LocalGL/Green/MackeyFormula.lean"
  lines: "218-218"
  statement_hash: "bae705f0b4af"
  proof_hash: "d5fd73c479f9"
uses_definitions: []
---

## Statement

Let $`k`$ be a field. Write $`\mathrm{Sim}(k)`$ for the set of similarity classes of pairs $`(n,A)`$ with $`n\in\mathbb N`$ and $`A\in\mathrm{End}_k(k^n)`$. Two pairs are equivalent when a $`k`$-linear isomorphism between their underlying spaces conjugates the first endomorphism to the second. For a class $`a`$, write $`(\dim a,A)`$ for its chosen representative. An element of $`\mathrm{Hall}(k)`$ is a [function](grh_hall.md) $`F\colon\mathrm{Sim}(k)\to\mathbb C`$.

For classes $`a,b`$ with chosen representatives $`(\dim a,A)`$ and $`(\dim b,B)`$, put $`V=k^{\dim a}`$, $`W=k^{\dim b}`$, and $`X=\mathrm{Hom}_k(W,V)`$. For $`x\in X`$, let $`T_x`$ be the endomorphism of $`W\times V`$ given by $`T_x(w,v)=(Bw,x(w)+Av)`$. Write $`[T_x]`$ for its similarity class, obtained by expressing $`T_x`$ in a chosen basis. The defining [block average](grh_block_average.md) is

```math
\mathrm{Av}F(a,b)=\frac{\sum_{x\in X}F([T_x])}{|X|}.
```

Here the sum is the sum of the nonzero terms when there are finitely many of them, and is zero otherwise. The denominator is the cardinality of $`X`$ as a natural number, viewed in $`\mathbb C`$. It is taken to be zero when $`X`$ is infinite, and division by zero in $`\mathbb C`$ returns zero.

We say that $`F`$ is cuspidal if, for every $`a,b\in\mathrm{Sim}(k)`$, $`\dim a\ne 0`$ and $`\dim b\ne 0`$ imply $`\mathrm{Av}F(a,b)=0`$.


## Formalization

[Pinned Lean declaration](https://github.com/lsernau/grh-lean/blob/72fead102f663d5c7a407964a13dc0cf9d977207/grh-compact/src/Lib/LocalGL/Green/MackeyFormula.lean#L218-L218)

```lean
/-- F is cuspidal: its average over block triangular endomorphisms with diagonal blocks a, b
vanishes whenever both a and b have nonzero dimension. -/
def Hall.IsCuspidal (F : Hall k) := ∀ a b, a.dim ≠ 0 → b.dim ≠ 0 → F.blockAverage a b = 0
```
