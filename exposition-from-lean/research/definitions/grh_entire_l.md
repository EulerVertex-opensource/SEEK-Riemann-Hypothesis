---
type: definition
title: "Entire completion of a Dirichlet L-function: pole-removed L-function for the trivial character"
status: draft
depends_on: []
tags: [lean, lean-source-deps, grh-lean, grh-batch1]
formal:
  system: lean4
  decl: "entireL"
  module: "Lib.General.NumberTheory.QuadField"
  repo: "https://github.com/lsernau/grh-lean"
  rev: "72fead102f663d5c7a407964a13dc0cf9d977207"
  file: "Lib/General/NumberTheory/QuadField.lean"
  lines: "31-31"
  statement_hash: "09eabc3b9ec9"
  proof_hash: "3f0d5c697d32"
---

## Statement

We write $`L^{\mathrm{ent}}(\chi,\cdot)`$ for the function $`\mathbb{C}\to\mathbb{C}`$ assigned to a Dirichlet character $`\chi`$ modulo $`N`$ as follows. For $`\chi\neq 1`$ the function is the Dirichlet $`L`$-function $`L(\chi,s)`$ of $`\chi`$. For $`\chi=1`$ it is the pole-removed function $`L_1^{(N)}`$.

**Scope.** $`N`$ is a natural number with $`N\neq 0`$, and $`\chi`$ is a Dirichlet character modulo $`N`$ with values in $`\mathbb C`$. The case distinction is on whether $`\chi`$ equals the trivial character modulo $`N`$.

**Definition.**

```math
L^{\mathrm{ent}}(\chi,s)=
\begin{cases}
L_1^{(N)}(s) & \text{if } \chi=1,\\
L(\chi,s) & \text{otherwise,}
\end{cases}
\qquad s\in\mathbb{C}.
```

Here $`L(\chi,s)`$ is the Dirichlet $`L`$-function of $`\chi`$, regarded as a function on $`\mathbb Z/N\mathbb Z`$.

$`L_1^{(N)}`$ is the function $`\mathbb{C}\to\mathbb{C}`$ given by

```math
L_1^{(N)}(s)=
\begin{cases}
\displaystyle\prod_{p\mid N}\bigl(1-p^{-1}\bigr) & \text{if } s=1,\\[2mm]
(s-1)\,L(\mathbf 1_N,s) & \text{if } s\neq 1,
\end{cases}
```

where the product runs over the primes $`p`$ dividing $`N`$ and $`L(\mathbf 1_N,s)`$ is the $`L`$-function of the trivial character $`\mathbf 1_N`$ modulo $`N`$. The definition does not need the internal form of $`L(\mathbf 1_N,s)`$. The two branches are different normalizations. In the trivial case the output is $`(s-1)L`$ with the value at $`1`$ filled in, not $`L`$ itself.


## Formalization

[Pinned Lean declaration](https://github.com/lsernau/grh-lean/blob/72fead102f663d5c7a407964a13dc0cf9d977207/grh-compact/src/Lib/General/NumberTheory/QuadField.lean#L31-L31)

```lean
def entireL := ite (χ = 1) (DirichletCharacter.LFunctionTrivChar₁ N) χ.LFunction
```
