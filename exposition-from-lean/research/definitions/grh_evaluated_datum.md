---
type: definition
title: "Finite evaluation of two consecutive translated lift data"
status: draft
depends_on: [grh_pair_eval_y, grh_arrow_product, grh_translated_upsilon, grh_data_tame_char, grh_g_prod, grh_space_y, grh_std_space_2, grh_space_hom, grh_space_finite_part, grh_lift_weil_fin, grh_chain_char, grh_flip_coords, grh_flip_space, grh_arrow_pair_fin_eval, grh_stacked_t_fin, grh_arrow_tensor]
tags: [lean, lean-source-deps, grh-lean, native]
formal:
  system: lean4
  decl: "Data.evaluatedDatum"
  module: "New.Seesaw.GradingsOfY"
  repo: "https://github.com/lsernau/grh-lean"
  rev: "72fead102f663d5c7a407964a13dc0cf9d977207"
  file: "New/Seesaw/GradingsOfY.lean"
  lines: "221-222"
  statement_hash: "4371e0f934a7"
  proof_hash: "84299b1a2431"
uses_definitions: []
---

## Statement

Let $`P`$ be a parameter record, $`D`$ admissible data for $`P`$, and $`E`$ its associated CM field. Take a [tame character](grh_data_tame_char.md) $`\vartheta`$ of $`D`$, a family $`y=(y_j)_{j\in\mathbb N}`$ with $`y_j\in G_f(E,I_j)`$ for every $`j`$, where $`I_j`$ is the basis index set of $`Y_j`$, and an index $`i\in\mathbb N`$. Here $`G_f(E,I_j)`$ consists of invertible matrices $`h`$ over the finite adeles of $`E`$, indexed by $`I_j`$, satisfying $`h^*h=1`$, where $`*`$ is conjugate transpose in the finite adelic frame. The tame datum $`\vartheta`$ consists of a continuous circle-valued character of the norm-one adeles that is trivial on rational points, a finite set $`Q`$ of finite places, and residue-field characters $`\psi_w`$. On norm-one adeles with integral finite part, the character is the product of the residue characters evaluated on that finite part, with archimedean weight zero. The characters $`\psi_w`$ are trivial outside $`Q`$, the set $`Q`$ is disjoint from its conjugate, and $`\prod_{w\in Q}|k_w|`$ is coprime to $`gN`$, where $`g`$ is the [product of the two primes](grh_g_prod.md), $`N`$ is the level prime, and $`k_w`$ is the residue field at $`w`$.

Write $`Y_j`$ for the [chosen Hermitian space](grh_space_y.md) with its adelic frame, and $`I_{X_j}`$ for the [standard definite Hermitian space](grh_std_space_2.md) on the index set $`X_j`$, with identity Gram matrix and identity frame. The index set $`X_j`$ is $`\{0,\ldots,\max(n_j-1,0)-1\}\sqcup\{e\}`$, with $`n_j=\max(r+1-m,0)+j(5r+1)`$, where $`r`$ is the row rank and $`m`$ the number of theta lifts. For Hermitian spaces $`S,T`$, write $`\mathrm{Hom}(S,T)`$ for the [Hermitian Hom space](grh_space_hom.md), with Gram matrix $`J_T\otimes (J_S^{-1})^{\mathsf T}`$ and frame $`x_T\otimes(x_S^{-1})^{\mathsf T}`$. Write $`\mathcal W_f(W)`$ for the [finite part](grh_space_finite_part.md), the complex span in the adelic Weil model $`\mathcal S(W)`$ of the finite Heisenberg translates of the vacuum.

For each $`j\in\mathbb N`$, let $`\Upsilon_j=\Upsilon^Y_{\vartheta,j}\in\mathcal W_f(\mathrm{Hom}(Y_j,Y_{j+1}))`$. It is the vacuum datum given by the indicator of the block inclusion $`\binom{1}{0}`$ at the level formed from the chosen places and the places in $`Q`$. Define $`u_j`$ by applying the [rank-twisted finite Weil representation](grh_lift_weil_fin.md) on $`\mathcal W_f(\mathrm{Hom}(Y_j,Y_{j+1}))`$ to $`\Upsilon_j`$, using the ordered pair $`(y_j,y_{j+1})`$ and the [chain character](grh_chain_char.md) $`\mu^0_{j+1}\vartheta^{j+1}`$; thus $`u_j=y\cdot\Upsilon^Y_{\vartheta,j}`$ is the [translated vacuum datum](grh_translated_upsilon.md). In this character formula, $`\vartheta`$ denotes its underlying automorphic character.

Let $`a=2i`$, $`b=2i+1`$, and $`c=2i+2`$. Apply the [arrow product](grh_arrow_product.md) $`\star`$ to the underlying Weil vectors $`u_a`$ and $`u_b`$ in that order. This bilinear map carries the first vector from $`\mathcal S(\mathrm{Hom}(Y_a,Y_b))`$ to $`\mathcal S(\mathrm{Hom}(Y_b,Y_a^-))`$ by the scaled adjoint [change of coordinates](grh_flip_coords.md) for the fixed integral finite idele of norm $`-1`$, then takes its box product with the second vector. The result lies in $`\mathcal S(\mathrm{Hom}(Y_b,Y_a^-\oplus Y_c))`$, where $`Y_a^-`$ is the [opposite framed space](grh_flip_space.md), with the negated form and its prescribed scaled frame.

Set $`\rho=\max(\lfloor m/2\rfloor-1,0)`$ and let $`L_i=\mathrm{ev}_i`$ be the [finite evaluation](grh_pair_eval_y.md) of the $`i`$th pair. For $`i<\rho`$, $`L_i`$ is the finite evaluation of the middle pair formed from the chosen gradings of $`Y_a,Y_b,Y_c`$. For $`i=\rho`$, it is the finite evaluation of the last pair, using the chosen gradings of $`Y_a,Y_b`$ and the string-free last grading of $`Y_c`$ at $`c=m`$. In both branches, the [finite evaluation](grh_arrow_pair_fin_eval.md) $`\mathrm{ev}_{\mathsf A}`$ of the pair $`\mathsf A`$ applies the finite Heisenberg operator at the pair's [finite stacked coordinates](grh_stacked_t_fin.md) $`\mathbf t`$, takes the finite zero term along the pair's splitting, and applies the chosen left inverse of the [arrow tensor map](grh_arrow_tensor.md) $`\star_\otimes`$. For $`i>\rho`$, $`L_i`$ is the zero map.

We write $`\Upsilon^{\mathrm{ev}}_{\vartheta,i}(y)`$ for the evaluated datum

```math
\Upsilon^{\mathrm{ev}}_{\vartheta,i}(y)
= \mathrm{ev}_i\bigl(u_a\star u_b\bigr)
\in \mathcal W_f(\mathrm{Hom}(I_{X_a},I_{X_b}))\otimes_{\mathbb C}\mathcal W_f(\mathrm{Hom}(I_{X_b},I_{X_c})).
```

The tensor product is algebraic. The definition applies to every $`i\in\mathbb N`$ and gives zero for $`i>\rho`$.

## Formalization

[Pinned Lean declaration](https://github.com/lsernau/grh-lean/blob/72fead102f663d5c7a407964a13dc0cf9d977207/grh-compact/src/New/Seesaw/GradingsOfY.lean#L221-L222)

```lean
/-- The finite evaluation `Data.pairEvalY` of pair i on the data of lifts 2i+1 and 2i+2, moved by
(y_{2i}, y_{2i+1}) and (y_{2i+1}, y_{2i+2}) as in `Data.translatedUpsilon`. -/
def Data.evaluatedDatum ϑ y i :=
  D.pairEvalY i (arrowProduct (translatedUpsilon ϑ y _).1 (translatedUpsilon ϑ y _).1)
```
