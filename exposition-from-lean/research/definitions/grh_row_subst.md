---
type: definition
title: "Row substitution algebra homomorphism between matrix polynomial rings"
status: draft
depends_on: []
tags: [lean, lean-source-deps, grh-lean, grh-batch1]
formal:
  system: lean4
  decl: "rowSubst"
  module: "Lib.General.Algebra.ZerosCostDegree"
  repo: "https://github.com/lsernau/grh-lean"
  rev: "72fead102f663d5c7a407964a13dc0cf9d977207"
  file: "Lib/General/Algebra/ZerosCostDegree.lean"
  lines: "137-138"
  statement_hash: "8ced56428a9c"
  proof_hash: "cd9724c08edf"
---

## Statement

We write $`f\mapsto f(zY)`$ for the $`R`$-algebra homomorphism that replaces each variable of a matrix polynomial ring on the index family $`n'`$ by an $`R`$-linear combination of variables of the matrix polynomial ring on the index family $`n`$, with coefficients taken from the matrices $`z_\tau`$.

**Scope and conventions.** $`R`$ is a commutative ring and $`\Phi`$ is an arbitrary type. For each $`\tau\in\Phi`$, $`n'_\tau`$ is an arbitrary type and $`n_\tau`$ is equipped with a finite set containing all its elements. For each $`\tau`$, $`z_\tau`$ is a matrix over $`R`$ whose rows are indexed by $`n'_\tau`$ and whose columns are indexed by $`n_\tau`$. For a set $`I`$, the polynomial ring in row- and column-indexed variables is $`R[x_{i,k} : i\in I,\ k\in\mathbb N]`$, the polynomial ring over $`R`$ in one variable for each pair $`(i,k)\in I\times\mathbb N`$. We write its variables as $`X`$ on the source side and $`Y`$ on the target side.

**Definition.** The homomorphism is

```math
f\mapsto f(zY):\ R\big[X_{(s,j)} : s\in\textstyle\bigsqcup_{\tau}n'_\tau,\ j\in\mathbb N\big]\to_{R\text{-alg}}R\big[Y_{(s,j)} : s\in\textstyle\bigsqcup_{\tau}n_\tau,\ j\in\mathbb N\big].
```

It is the evaluation homomorphism of the following assignment on variables. For a variable $`X_{((\tau,i),j)}`$ with $`\tau\in\Phi`$, $`i\in n'_\tau`$ and $`j\in\mathbb N`$:

```math
X_{((\tau,i),j)}(zY)=\sum_{a\in n_\tau} (z_\tau)_{i,a}\; Y_{((\tau,a),j)}.
```

The row index $`i`$ is replaced by a combination of the rows $`a`$ of the same block $`\tau`$, and the column index $`j`$ is unchanged. Being an $`R`$-algebra homomorphism, $`f\mapsto f(zY)`$ is determined by these values on the variables.


## Formalization

[Pinned Lean declaration](https://github.com/lsernau/grh-lean/blob/72fead102f663d5c7a407964a13dc0cf9d977207/grh-compact/src/Lib/General/Algebra/ZerosCostDegree.lean#L137-L138)

```lean
def rowSubst : MatrixPoly (Σ τ, n' τ) R →ₐ[R] MatrixPoly (Σ τ, n τ) R := aeval fun x ↦ ∑ a,
  z _ x.1.2 a • X (⟨_, a⟩, x.2)
```
