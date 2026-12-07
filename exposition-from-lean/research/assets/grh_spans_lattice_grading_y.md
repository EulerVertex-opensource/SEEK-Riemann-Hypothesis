---
type: lemma
title: "The grading of $Y_k$ spans the lattice of its finite adelic frame"
status: draft
source:
  kind: note
depends_on: [grh_exists_space_y]
uses_definitions: [grh_grading_y, grh_idele_a, grh_pi_idele, grh_lattice_scale, grh_spans_lattice, grh_space_y, grh_parameters_2, grh_data_2, grh_chosen_idele, grh_graded_lattice_basis, grh_index_equiv_y]
tags: [lean, lean-source-deps, grh-lean, native]
formal:
  system: lean4
  decl: "Data.spansLattice_gradingY"
  module: "New.Seesaw.PairTensorData"
  repo: "https://github.com/lsernau/grh-lean"
  rev: "72fead102f663d5c7a407964a13dc0cf9d977207"
  file: "New/Seesaw/PairTensorData.lean"
  lines: "204-205"
  statement_hash: "a8a176f118a9"
  proof_hash: "2eeea2557c40"
---

## Statement

Let $`P`$ be a [parameter record](../definitions/grh_parameters_2.md) and $`D`$ an [admissible datum](../definitions/grh_data_2.md) over $`P`$. Let $`E`$ be the CM field of $`D`$ and $`m`$ its number of theta lifts, let $`\mathbb A_{E,f}`$ be the finite adele ring of $`E`$, and let $`\widehat{\mathcal O}_E\subseteq\mathbb A_{E,f}`$ be the subring of adeles integral at every finite place. Put $`\varrho=\max(\lfloor m/2\rfloor-1,0)`$. For every $`k\in\mathbb N`$ with $`k\le 2\varrho+1`$, let $`Y_k`$ be the [chosen adelically framed space](../definitions/grh_space_y.md) at $`k`$ and let $`\mathcal Y_k`$ be its [chosen grading](../definitions/grh_grading_y.md). Write $`I_k`$ for the basis index set of $`Y_k`$, $`X_k`$ for the other basis index set of $`D`$ at $`k`$, and $`L=2\varrho+1-k`$ for the string length.

Let $`\alpha_G=\alpha/\overline{\varpi_{\bar G}}`$ be the [Weil idele divided by the conjugate level generator](../definitions/grh_idele_a.md), where $`\varpi_{\bar G}`$ is the [chosen finite idele](../definitions/grh_chosen_idele.md) attached to $`\overline{\pi_G}`$. Let $`\pi\in\mathbb A_{E,f}^\times`$ also denote the [principal finite idele](../definitions/grh_pi_idele.md) of the chosen integer $`\pi`$ of $`D`$, and let $`u_k=(\alpha_G/\overline{\alpha_G})^{\lfloor(\max(m-k,0)+1)/2\rfloor}`$ be the [unitary lattice scale](../definitions/grh_lattice_scale.md), where the bar denotes CM conjugation. Let $`B_k=\mathbf B_{\sigma_k}(\alpha_G,\pi,u_k)`$ be the [graded lattice basis matrix](../definitions/grh_graded_lattice_basis.md) for these parameters, with rows and columns reindexed by the [index bijection](../definitions/grh_index_equiv_y.md) $`\sigma_k`$ of $`\mathcal Y_k`$ from $`X_k\sqcup\{0,\ldots,L-1\}`$ to $`I_k`$. In the coordinates before reindexing, when $`L`$ is even, this matrix is diagonal with entries $`1`$ on $`X_k`$ and string entry $`u_k\alpha_G^{-1}`$ at $`b`$ if $`2b< L`$, or $`u_k\overline{\alpha_G}`$ otherwise. When $`L`$ is odd, the string diagonal entries are all $`u_k`$, the diagonal entry at the distinguished last index of $`X_k`$ is $`\bar \pi^{-1}`$, and the other diagonal entries on $`X_k`$ are $`1`$. The sole off-diagonal entry in this odd case is $`u_k/(\bar \pi \pi)`$ in the middle string row and the distinguished last column of $`X_k`$.

There exists $`K\in\mathrm{GL}_{I_k}(\widehat{\mathcal O}_E)`$ such that the finite component of the adelic frame of $`Y_k`$ satisfies

```math
x_f(Y_k)=B_kK
```

as a matrix over $`\mathbb A_{E,f}`$. Thus $`x_f(Y_k)`$ and $`B_k`$ span the same column lattice over $`\widehat{\mathcal O}_E`$.

## Proof

By the defining conditions of an admissible datum, there is an $`e\in\mathbb N`$ with $`m=2^{e+1}`$. Put $`q=2^e`$. Then $`q\ge 1`$, $`m=2q`$, and $`\lfloor m/2\rfloor=q`$. Consequently $`\varrho=q-1`$ and $`2\varrho+1=m-1`$. The hypothesis $`k\le2\varrho+1`$ therefore gives $`k< m`$, including when $`k=2\varrho+1`$.

By definition, $`Y_k`$ is the witness chosen from [the existence of a Hermitian space](grh_exists_space_y.md) for $`Y_k`$ with a prescribed finite adelic frame. The specification of that witness, applied to $`k< m`$, supplies an element $`K`$ of the integral general linear group $`\mathrm{GL}_{I_k}(\widehat{\mathcal O}_E)`$ inside $`\mathrm{GL}_{I_k}(\mathbb A_{E,f})`$. Together with its congruence conditions at the chosen places, the specification gives the matrix identity

```math
x_f(Y_k)=\mathbf B_{\sigma_k}(\alpha_G,\pi,u_k)\,K.
```

By the definition of $`\mathcal Y_k`$, its index bijection is $`\sigma_k`$, so the bijection used in the displayed identity is exactly the one used to define $`B_k`$. The supplied $`K`$ lies in the image of $`\mathrm{GL}_{I_k}(\widehat{\mathcal O}_E)`$ inside $`\mathrm{GL}_{I_k}(\mathbb A_{E,f})`$ by the definition of the integral general linear group. Hence this $`K`$ shows that $`\mathcal Y_k`$ [spans the graded lattice](../definitions/grh_spans_lattice.md) of $`(\alpha_G,\pi,u_k)`$. Right multiplication by $`K`$ expresses the columns of $`x_f(Y_k)`$ as integral adelic combinations of the columns of $`B_k`$, and right multiplication by $`K^{-1}`$ gives the reverse inclusion.

## Formalization

[Pinned Lean declaration](https://github.com/lsernau/grh-lean/blob/72fead102f663d5c7a407964a13dc0cf9d977207/grh-compact/src/New/Seesaw/PairTensorData.lean#L204-L205)

```lean
lemma spansLattice_gradingY k hk : (gradingY k hk).SpansLattice D.ideleA D.piIdele
  (D.latticeScale k) := by grind [Grading.SpansLattice, gradingY, spaceY]
```
