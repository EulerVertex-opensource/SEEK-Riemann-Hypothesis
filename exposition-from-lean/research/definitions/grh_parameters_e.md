---
type: definition
title: "Cyclotomic splitting field over the parameter quadratic field"
status: draft
depends_on: [grh_parameters_n1, grh_parameters_k, grh_parameters_2]
tags: [lean, lean-source-deps, grh-lean, grh-batch1]
formal:
  system: lean4
  decl: "Parameters.E"
  module: "New.Data.Different"
  repo: "https://github.com/lsernau/grh-lean"
  rev: "72fead102f663d5c7a407964a13dc0cf9d977207"
  file: "New/Data/Different.lean"
  lines: "79-79"
  statement_hash: "13071cea84a8"
  proof_hash: "3976b6ed2d3b"
uses_definitions: []
---

## Statement

For a [parameter record](grh_parameters_2.md) $`P=(N_0,d)`$ with $`N_0,d\in\mathbb N`$, $`18480\mid N_0`$, $`d`$ prime, $`N_0\mid 2(d+1)`$, and $`N_0\nmid d+1`$, and for each $`s\in\mathbb N`$, we write $`E=E(P,s)`$ for the splitting field of the $`N_1(P,s)`$th cyclotomic polynomial over the [imaginary quadratic field](grh_parameters_k.md) $`K=K(P)`$. It is a field and a $`K(P)`$-algebra, and it is a number field (of characteristic zero and finite-dimensional over $`\mathbb Q`$):
```math
\begin{aligned}
\ell_3(s)&=\begin{cases}0,&s=0,\\ \lfloor\log_3 s\rfloor,&s\ge 1,\end{cases}\\
N_1(P,s)&=N_0\,3^{\ell_3(s)+5}2^s,\\
K(P)&=\mathbb Q(i\sqrt d)\subseteq\mathbb C,\\
E(P,s)&=\text{the splitting field of }\Phi_{N_1(P,s)}\text{ over }K(P).
\end{aligned}
```
Here $`N_1(P,s)`$ is the [natural number](grh_parameters_n1.md) $`N_1`$, $`i^2=-1`$, $`\sqrt d`$ is the nonnegative square root of the natural number $`d`$, and $`\Phi_n`$ denotes the $`n`$th cyclotomic polynomial with coefficients mapped into $`K(P)`$; the splitting field is the chosen algebraic construction, with its structural embedding of $`K(P)`$.


## Formalization

[Pinned Lean declaration](https://github.com/lsernau/grh-lean/blob/72fead102f663d5c7a407964a13dc0cf9d977207/grh-compact/src/New/Data/Different.lean#L79-L79)

```lean
def E := CyclotomicField (P.N₁ s) P.K deriving Field, Algebra P.K, NumberField
```
