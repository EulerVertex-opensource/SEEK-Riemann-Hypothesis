---
type: definition
title: "Normalized weighted von Mangoldt sum in a residue class"
status: draft
depends_on: [grh_lambda_class]
tags: [lean, lean-source-deps, grh-lean, grh-batch1]
formal:
  system: lean4
  decl: "lambdaSum"
  module: "New.Endgame.PrimeError"
  repo: "https://github.com/lsernau/grh-lean"
  rev: "72fead102f663d5c7a407964a13dc0cf9d977207"
  file: "New/Endgame/PrimeError.lean"
  lines: "29-29"
  statement_hash: "636298a0ff26"
  proof_hash: "cee767a825f9"
uses_definitions: []
---

## Statement

For a prime natural number $`d`$, a natural number $`M`$, a natural exponent $`r`$, and a real number $`y`$, we write $`S_{d,M,r}(y)`$ for the real-valued normalized weighted sum
```math
S_{d,M,r}(y)
=
\frac{\displaystyle\sum_{k=1}^{\lfloor y\rfloor_{\mathbb N}}
\frac{\lambda_{d,M}(k)}{k}\,k^r}{y^r},
\qquad
\lambda_{d,M}(k)=
\begin{cases}
\Lambda(k)\bigl(1-\chi_K(k)\bigr),&k\equiv 1\ (\mathbb Z/M\mathbb Z),\\
0,&\text{otherwise},
\end{cases}
```
where $`\lambda_{d,M}`$ is the [weighted von Mangoldt function](grh_lambda_class.md), $`\Lambda`$ is the von Mangoldt function and $`\chi_K`$ is the integer-valued quadratic Dirichlet character modulo $`d`$, given by the quadratic character $`\left(\frac{\cdot}{d}\right)`$ of $`\mathbb Z/d\mathbb Z`$, with its values viewed in $`\mathbb R`$. Here $`\lfloor y\rfloor_{\mathbb N}=\max\{\lfloor y\rfloor,0\}`$, and the sum ranges over natural numbers $`k`$ with $`1\le k\le\lfloor y\rfloor_{\mathbb N}`$; an empty sum is zero. For $`M=0`$, the residue condition is interpreted in $`\mathbb Z/0\mathbb Z=\mathbb Z`$, so it means $`k=1`$. All powers are ordinary natural-number powers, including $`x^0=1`$ for every real $`x`$. Division is real division with $`a/0=0`$. No positivity assumption on $`y`$ is imposed; in particular, this definition gives zero for $`y\le0`$.


## Formalization

[Pinned Lean declaration](https://github.com/lsernau/grh-lean/blob/72fead102f663d5c7a407964a13dc0cf9d977207/grh-compact/src/New/Endgame/PrimeError.lean#L29-L29)

```lean
def lambdaSum r y := (∑ k ∈ Icc 1 ⌊y⌋₊, lambdaClass d M k / k * k ^ r) / y ^ r
```
