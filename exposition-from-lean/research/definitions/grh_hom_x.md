---
type: definition
title: "The standard Hermitian space of maps from level $j$ to level $j+1$"
status: draft
depends_on: [grh_std_space_2, grh_data_e, grh_data_x, grh_data_2, grh_space_hom, grh_space_2, grh_std_form_2]
tags: [lean, lean-source-deps, grh-lean, native]
formal:
  system: lean4
  decl: "Data.homX"
  module: "New.Exchange.CrudeModularData"
  repo: "https://github.com/lsernau/grh-lean"
  rev: "72fead102f663d5c7a407964a13dc0cf9d977207"
  file: "New/Exchange/CrudeModularData.lean"
  lines: "35-35"
  statement_hash: "6ff7851aa649"
  proof_hash: "0220a0842de1"
uses_definitions: []
---

## Statement

Let $`P`$ be a parameter record, let $`D`$ be [admissible data](grh_data_2.md) for $`P`$, and let $`j\in\mathbb N`$. Write $`E`$ for the [CM field](grh_data_e.md) of $`D`$, the cyclotomic extension of the quadratic field $`K`$ of $`P`$ of order $`N_1=N_1(s)`$, where $`s`$ is the exponent of $`D`$, equipped with the specified CM type over $`K`$. Let $`r`$ be the row rank of $`D`$ and $`m`$ its number of theta lifts. For $`\ell\in\mathbb N`$, put $`k=\max(r+1-m,0)`$, $`t=5r`$, and $`n_\ell=k+\ell(t+1)`$. The [basis index set](grh_data_x.md) is $`X_\ell=\{0,\ldots,\max(n_\ell-1,0)-1\}\sqcup\{e\}`$, where the first part is empty when $`n_\ell\le 1`$ and $`e`$ is the distinguished extra index.

We write $`\mathrm{Hom}(X_j,X_{j+1})`$ for the Hermitian space of $`E`$-linear maps $`E^{X_j}\to E^{X_{j+1}}`$ obtained as the [Hermitian Hom space](grh_space_hom.md) of the two [standard definite spaces](grh_std_space_2.md). The maps are represented by matrices with rows indexed by $`X_{j+1}`$ and columns indexed by $`X_j`$. The Hermitian space itself is indexed by $`B=X_{j+1}\times X_j`$, in that order. Its sign vector $`\varepsilon\colon B\to\mathbb Z^\times`$ is the product of the target and source signs, both constantly $`+1`$, so $`\varepsilon(b)=+1`$ for every $`b\in B`$.

As a [space](grh_space_2.md), its Gram matrix $`J\in\mathrm{Mat}_{B\times B}(E)`$ and its adelic frame $`x\in\mathrm{GL}_B(\mathbb A_E)`$ are

```math
J=I_{X_{j+1}}\otimes (I_{X_j}^{-1})^{\mathsf T}=I_B,
\qquad
x=I_{X_{j+1}}\otimes (I_{X_j}^{-1})^{\mathsf T}=I_B.
```

Here $`\otimes`$ is the Kronecker product. The formula for $`J`$ is over $`E`$, and the formula for $`x`$ is over $`\mathbb A_E=(\prod_{w\mid\infty}\mathbb C)\times\mathbb A_{E,f}`$, with $`\mathbb A_{E,f}`$ the finite adele ring. The inverse of the frame is also $`I_B`$. The required Gram identity is

```math
x^*\,\iota(J)\,x=J_{\varepsilon,\mathbb A}=I_B,
```

where $`x^*`$ is the conjugate transpose and $`\iota(J)`$ applies the diagonal adele embedding entrywise, using the chosen complex embedding at each infinite place. The [standard adelic sign form](grh_std_form_2.md) $`J_{\varepsilon,\mathbb A}`$ has diagonal $`\varepsilon`$ at every infinite place and is the identity at the finite places.


## Formalization

[Pinned Lean declaration](https://github.com/lsernau/grh-lean/blob/72fead102f663d5c7a407964a13dc0cf9d977207/grh-compact/src/New/Exchange/CrudeModularData.lean#L35-L35)

```lean
/-- The hermitian space Hom(X_j, X_{j+1}) of the standard definite spaces on the index sets X_j
and X_{j+1}. -/
abbrev Data.homX (j : ℕ) := (stdSpace D.E (D.X j)).hom (stdSpace _ (D.X (j + 1)))
```
