---
type: definition
title: "Quadratic-character-weighted von Mangoldt function in a residue class"
status: draft
depends_on: []
uses_definitions: [grh_chi_k_2]
tags: [lean, lean-source-deps, grh-lean, grh-batch1]
formal:
  system: lean4
  decl: "lambdaClass"
  module: "New.Endgame.PrimeError"
  repo: "https://github.com/lsernau/grh-lean"
  rev: "72fead102f663d5c7a407964a13dc0cf9d977207"
  file: "New/Endgame/PrimeError.lean"
  lines: "25-25"
  statement_hash: "725215d1b5fb"
  proof_hash: "8ed2f509b4e5"
---

## Statement

For each prime natural number $`d`$ and each $`M\in\mathbb N`$, we write $`\lambda_{d,M}:\mathbb N\to\mathbb R`$ for the von Mangoldt function restricted to the residue class of $`1`$ modulo $`M`$, weighted by one minus the integer-valued quadratic character $`\chi_K`$ modulo $`d`$.
```math
\chi_K(a):=\left(\frac{a}{d}\right)\in\mathbb Z\quad(a\in\mathbb Z/d\mathbb Z),
\qquad
\lambda_{d,M}(\nu):=
\begin{cases}
\Lambda(\nu)\bigl(1-\chi_K(\nu\bmod d)\bigr),
& \nu\equiv 1\ (\mathbb Z/M\mathbb Z),\\
0,&\text{otherwise},
\end{cases}
\quad \nu\in\mathbb N.
```
Here $`\Lambda:\mathbb N\to\mathbb R`$ is the von Mangoldt function, and $`\left(\frac{\cdot}{d}\right)`$ is the quadratic character of the finite field $`\mathbb Z/d\mathbb Z`$. No positivity assumption is imposed on $`M`$. With the convention $`\mathbb Z/0\mathbb Z=\mathbb Z`$, the residue condition means $`\nu=1`$ when $`M=0`$; when $`M=1`$, it holds for every $`\nu`$.


## Formalization

[Pinned Lean declaration](https://github.com/lsernau/grh-lean/blob/72fead102f663d5c7a407964a13dc0cf9d977207/grh-compact/src/New/Endgame/PrimeError.lean#L25-L25)

```lean
def lambdaClass ν := @residueClass M 1 ν * (1 - chiK d ν)
```
