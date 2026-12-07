---
type: definition
title: "Chosen grading of the Hermitian space at level $k$"
status: draft
depends_on: [grh_data_u3f1, grh_space_y, grh_weil_data, grh_g_prod, grh_data_e, grh_grading_2, grh_data_n_2, grh_index_equiv_y, grh_graded_gram, grh_sqrt_neg_d_in_e]
tags: [lean, lean-source-deps, grh-lean, native]
formal:
  system: lean4
  decl: "Data.gradingY"
  module: "New.Seesaw.GradingsOfY"
  repo: "https://github.com/lsernau/grh-lean"
  rev: "72fead102f663d5c7a407964a13dc0cf9d977207"
  file: "New/Seesaw/GradingsOfY.lean"
  lines: "193-196"
  statement_hash: "798873dce764"
  proof_hash: "18fa0516a916"
uses_definitions: [grh_filling, grh_rel_different_gen]
---

## Statement

Let $`P`$ be a parameter record, let $`D`$ be admissible data for $`P`$, and let $`k\in\mathbb N`$ satisfy $`k\le 2\varrho+1`$, where $`m`$ is the number of theta lifts and $`\varrho=\max(\lfloor m/2\rfloor-1,0)`$ is the [truncated half-count](grh_data_u3f1.md). Set $`\ell=2\varrho+1-k`$. The bound on $`k`$ makes this subtraction nonnegative. The data give $`m=2^{q+1}`$ for some $`q\in\mathbb N`$, so $`2\varrho+1=m-1`$ and $`k< m`$.

Write $`E`$ for the [CM field](grh_data_e.md) of $`D`$, $`Y_k`$ for the [chosen Hermitian space](grh_space_y.md) with its adelic frame, and $`X_k`$ and $`I_k`$ for the two finite basis index sets, with $`I_k`$ the index set of $`Y_k`$. Let $`N`$ be the [chosen level prime](grh_data_n_2.md), viewed in $`E`$. We write $`\mathcal Y_k`$ for the following [grading](grh_grading_2.md) of $`Y_k`$ with parameters $`(N,X_k,\ell)`$.

- Its index bijection is the specific [map](grh_index_equiv_y.md) $`\sigma_k\colon X_k\sqcup\{0,\ldots,\ell-1\}\to I_k`$, where the string $`\{0,\ldots,\ell-1\}`$ is empty when $`\ell=0`$. At $`k=0`$, the map keeps the $`X_0`$ indices and sends the string indices in order to $`e_0,\ldots,e_{\varrho-1},z,e^*_{\varrho-1},\ldots,e^*_0`$. At $`k>0`$, it is the bijection chosen from equality of the two finite cardinalities.
- It is required that the Gram matrix of $`Y_k`$ equals the [graded Gram matrix](grh_graded_gram.md) $`J_{\sigma_k,N}`$. In the indexing given by $`\sigma_k`$, the $`X_k`$ block is the identity and the two mixed blocks are zero. For string indices $`a,b\in\{0,\ldots,\ell-1\}`$, the entry is

  $`\displaystyle \begin{cases} -N & \text{if } a=b \text{ and } a+b=\ell-1,\\ 1 & \text{if } a\ne b \text{ and } a+b=\ell-1,\\ 0 & \text{otherwise}. \end{cases}`$

  When $`\ell=0`$, the matrix has only the $`X_k`$ block.
- It is required that $`N\ne0`$ and $`\overline N=N`$, where the bar denotes CM conjugation in $`E`$.
- Its scalar is the element

  $`\displaystyle c=-\bigl(j\,(g_0g_1)\,\varpi\bigr)^{-1}\in E,`$

  for which $`c\ne0`$ and $`\overline c=c`$ are required. Here $`g_0,g_1`$ are the two primes of the data, and $`g_0g_1=g`$ is [their product](grh_g_prod.md), viewed in $`E`$. The scalar $`j`$ is the specified element $`-u^{-1}`$ of the [Weil data](grh_weil_data.md) $`\mathcal W_E`$, with $`u=\sqrt{-d}`$ the [element of the ring of integers](grh_sqrt_neg_d_in_e.md) viewed in $`E`$. Let $`s`$ be the exponent of $`D`$. Here $`\varpi`$ is the image in $`E`$ of $`\varpi(P,s)\in\mathcal O_E`$, the generator of the different over $`\mathbb Z`$ used in the [filling attached](grh_filling.md) to $`D`$. Explicitly, $`\varpi(P,s)=\eta\delta_{E/K}u`$, where $`\delta_{E/K}`$ is the [relative different generator](grh_rel_different_gen.md) for $`(P,s)`$ and $`\eta`$ is the same unit chosen in the filling, with $`\bar\eta\eta=1`$ and $`\overline{\eta\delta_{E/K}}=\eta\delta_{E/K}`$. It satisfies $`\overline\varpi=-\varpi`$.

## Formalization

[Pinned Lean declaration](https://github.com/lsernau/grh-lean/blob/72fead102f663d5c7a407964a13dc0cf9d977207/grh-compact/src/New/Seesaw/GradingsOfY.lean#L193-L196)

```lean
/-- For k < m, a chosen grading of Y_k as X_k plus a string of length m − 1 − k, with the
indexing `Data.indexEquivY` and the constant c = −(ȷgϖ)⁻¹, ϖ a generator of the different. -/
def Data.gradingY k (hk : k ≤ 2 * D.ϱ + 1 := by omega) := (⟨D.indexEquivY k (by grind), by grind
  [spaceY], by simp [ne], -(WeilData.j * (D.gProd * P.ϖ D.s) : D.E)⁻¹, by
    simp [ne, ne_zero_of_differentIdeal_eq_span P.different_eq_span_varpi,
      ← coe_star_ringOfIntegers, P.star_ϖ]⟩ : Grading (D.spaceY k) D.N _ _)
```
