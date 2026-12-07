---
type: lemma
title: "Schur matrices of diagonal inputs"
status: draft
source:
  kind: note
depends_on: [grh_schur_diagonal_eq_prod]
uses_definitions: [grh_schur_2, grh_tableau_weight, grh_weyl_index_fam, grh_std_tableau]
tags: [lean, lean-source-deps, grh-lean, native]
formal:
  system: lean4
  decl: "schur_diagonal"
  module: "Lib.GLn.SchurModule.SchurMatrix"
  repo: "https://github.com/lsernau/grh-lean"
  rev: "72fead102f663d5c7a407964a13dc0cf9d977207"
  file: "Lib/GLn/SchurModule/SchurMatrix.lean"
  lines: "135-136"
  statement_hash: "a3e914ddc3a8"
  proof_hash: "97f346b11da1"
---

## Statement

Let $`R`$ be a commutative ring, let $`\Phi`$ be a finite set, and for each $`\tau\in\Phi`$ let $`n_\tau`$ be a finite set. Write $`N_\tau=|n_\tau|`$ and $`\mathrm{Fin}(m)=\{0,\ldots,m-1\}`$, with $`\mathrm{Fin}(0)=\varnothing`$. Fix any family of functions $`\kappa_\tau\colon\mathbb N\to\mathbb N`$. For every family of functions $`x_\tau\colon n_\tau\to R`$, the [Schur matrix](../definitions/grh_schur_2.md) $`S_\kappa`$ of the tuple $`(\mathrm{diag}(x_\tau))_{\tau\in\Phi}`$ is diagonal. Its rows and columns are both indexed by the [index set](../definitions/grh_weyl_index_fam.md) $`I_{n,\kappa}`$. An index $`i`$ chooses, for each $`\tau`$, a filling $`i_\tau\in\mathcal T^{\mathrm{std}}(n_\tau,N_\tau,\kappa_\tau)`$, the set of [chosen standard tableaux](../definitions/grh_std_tableau.md), with entries $`i_\tau(h,j,s)\in n_\tau`$ for $`h\in\mathrm{Fin}(N_\tau)`$, $`j\in\mathrm{Fin}(\kappa_\tau(h))`$, and $`s\in\mathrm{Fin}(h)`$. The diagonal entry at $`i`$ is

```math
\prod_{\tau\in\Phi}\prod_{a\in n_\tau}x_\tau(a)^{\mathrm{wt}_i(\tau,a)},
\qquad
\mathrm{wt}_i(\tau,a)=\sum_{h\in\mathrm{Fin}(N_\tau)}\sum_{j\in\mathrm{Fin}(\kappa_\tau(h))}\bigl|\{s\in\mathrm{Fin}(h):i_\tau(h,j,s)=a\}\bigr|,
```

where $`\mathrm{wt}_i(\tau,a)`$ is the [multiplicity of the row label](../definitions/grh_tableau_weight.md) $`a`$ in the tableau at $`\tau`$. Empty sums are $`0`$, empty products are $`1`$, and $`r^0=1`$ for every $`r\in R`$.

## Proof

Since $`R`$ is a commutative ring, $`\Phi`$ is finite, each $`n_\tau`$ is a finite set of size $`N_\tau`$, and $`x_\tau\colon n_\tau\to R`$ is a family of functions for $`\kappa`$, the hypotheses of [the formula for the Schur matrix of a family of diagonal matrices](grh_schur_diagonal_eq_prod.md) hold. Applying that lemma shows that $`S_\kappa((\mathrm{diag}(x_\tau))_{\tau\in\Phi})`$ is diagonal with $`i`$-th diagonal entry $`\prod_{\tau\in\Phi}\prod_{h\in\mathrm{Fin}(N_\tau)}\prod_{j\in\mathrm{Fin}(\kappa_\tau(h))}\prod_{s\in\mathrm{Fin}(h)} x_\tau(i_\tau(h,j,s))`$. Since $`R`$ is commutative and every entry $`i_\tau(h,j,s)`$ lies in $`n_\tau`$, for each $`\tau\in\Phi`$ we may reorder and group the positions $`(h,j,s)`$ by their value $`a=i_\tau(h,j,s)\in n_\tau`$; each $`a\in n_\tau`$ occurs $`\mathrm{wt}_i(\tau,a)`$ times by definition, so the inner product over $`(h,j,s)`$ equals $`\prod_{a\in n_\tau}x_\tau(a)^{\mathrm{wt}_i(\tau,a)}`$.

## Formalization

[Pinned Lean declaration](https://github.com/lsernau/grh-lean/blob/72fead102f663d5c7a407964a13dc0cf9d977207/grh-compact/src/Lib/GLn/SchurModule/SchurMatrix.lean#L135-L136)

```lean
/-- The Schur matrix of a tuple of diagonal matrices diag(x_τ) is diagonal, with i-th entry ∏_τ
∏_a x_τ(a)^{w}, where w is the number of entries equal to a in the filling i_τ. -/
lemma schur_diagonal : schur κ (diagonal <| x ·) = diagonal (∏ τ, ∏ a, x τ a ^ tableauWeight · τ
  a) := by simp [tableauWeight, @prod_comm _ _ (n _), card_filter, -sum_boole]
```
