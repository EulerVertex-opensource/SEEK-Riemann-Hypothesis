---
type: lemma
title: "The highest vector is fixed by complex conjugation"
status: draft
source:
  kind: note
depends_on: []
uses_definitions: [grh_highest_vector, grh_perm_array, grh_weyl_index, grh_nabla_basis]
tags: [lean, lean-source-deps, grh-lean, native]
formal:
  system: lean4
  decl: "star_highestVector"
  module: "Lib.GLn.SchurModule.SchurOrthogonality"
  repo: "https://github.com/lsernau/grh-lean"
  rev: "72fead102f663d5c7a407964a13dc0cf9d977207"
  file: "Lib/GLn/SchurModule/SchurOrthogonality.lean"
  lines: "43-44"
  statement_hash: "e0a36680e416"
  proof_hash: "8adadb3925a8"
---

## Statement

Let $`\Phi`$ and $`n`$ be finite sets, let $`\kappa\colon\Phi\to(\mathbb N\to\mathbb N)`$, and let $`l\colon\Phi\to(n\to\mathbb Z)`$. The coordinates of the [highest vector](../definitions/grh_highest_vector.md) $`v^+=v^+_{\kappa,l}`$ are indexed by the [Weyl index set](../definitions/grh_weyl_index.md) $`I_{n,\kappa}`$, the set of families with one chosen standard filling in $`\mathcal T^{\mathrm{std}}(n,|n|,\kappa(\tau))`$ for each $`\tau\in\Phi`$. At a coordinate $`T`$, the value $`v^+(T)`$ is the evaluation of the [basis polynomial](../definitions/grh_nabla_basis.md) $`b_T^{\mathbb C,n,\kappa}`$ at the complex array $`y`$ given, for $`\tau\in\Phi`$, $`a\in n`$, and $`r\in\mathbb N`$, by

```math
y_{(\tau,a),r}=\begin{cases}
1 & \text{if } r=|\{j\in n:l(\tau)(j)>l(\tau)(a)\}|,\\
0 & \text{otherwise}.
\end{cases}
```

With complex conjugation acting coordinatewise, one has $`\overline{v^+}=v^+`$.

## Proof

The array $`y`$ has entries $`0`$ and $`1`$, which complex conjugation fixes, and Weyl evaluation commutes with complex conjugation because the basis polynomials have integer coefficients; hence $`\overline{v^+}=v^+`$.

## Formalization

[Pinned Lean declaration](https://github.com/lsernau/grh-lean/blob/72fead102f663d5c7a407964a13dc0cf9d977207/grh-compact/src/Lib/GLn/SchurModule/SchurOrthogonality.lean#L43-L44)

```lean
/-- The vector v⁺ = `highestVector` κ l equals its complex conjugate. -/
lemma star_highestVector : star (highestVector κ l) = highestVector κ l :=
  (star_weylEval _).trans (by rcongr; simp [permArray])
```
