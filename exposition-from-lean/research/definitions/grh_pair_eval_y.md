---
type: definition
title: "Finite evaluation for two consecutive arrows in the Y sequence"
status: draft
depends_on: [grh_data_u3f1, grh_grading_y, grh_last_grading, grh_middle_pair, grh_last_pair, grh_space_y, grh_flip_sum, grh_flip_space, grh_arrow_pair_fin_eval, grh_init_index, grh_stacked_t_fin, grh_arrow_pair_splitting, grh_fin_heis_op, grh_zero_term_fin, grh_arrow_tensor]
tags: [lean, lean-source-deps, grh-lean, native]
formal:
  system: lean4
  decl: "Data.pairEvalY"
  module: "New.Seesaw.GradingsOfY"
  repo: "https://github.com/lsernau/grh-lean"
  rev: "72fead102f663d5c7a407964a13dc0cf9d977207"
  file: "New/Seesaw/GradingsOfY.lean"
  lines: "206-209"
  statement_hash: "7d47926eb697"
  proof_hash: "384e97def7f2"
uses_definitions: [grh_weil_data]
---

## Statement

Let $`P`$ be a parameter record, let $`D`$ be admissible data for $`P`$, and let $`i\in\mathbb N`$. Use the CM field $`E`$ of $`D`$ with its specified CM type and Weil data. Let $`m`$ be the number of theta lifts and $`\rho=\max(\lfloor m/2\rfloor-1,0)`$ the [truncated half-count](grh_data_u3f1.md). For each $`j\in\mathbb N`$, write $`Y_j`$ for the [chosen Hermitian space](grh_space_y.md) with its adelic frame. Write $`I_{X_j}`$ for the standard Hermitian space over $`E`$ on the index set $`X_j=\{0,\ldots,\max(n_j-1,0)-1\}\sqcup\{*\}`$, with identity Gram matrix and identity adelic frame. Here $`n_j`$ is the rank at stage $`j`$, the first block is empty when $`n_j\le1`$, and $`*`$ indexes the last basis vector.

For framed Hermitian spaces $`U,W`$, write $`U^-\oplus W`$ for the [flipped orthogonal sum](grh_flip_sum.md), the orthogonal sum of the [opposite framed space](grh_flip_space.md) $`U^-`$ and $`W`$. The framed space $`\mathrm{Hom}(U,W)`$ has Gram matrix $`J_W\otimes(J_U^{-1})^{\mathsf T}`$ and adelic frame $`x_W\otimes(x_U^{-1})^{\mathsf T}`$. Write $`\mathcal S(V)`$ for the adelic Heisenberg vacuum model of a framed space $`V`$, with its $`L^1`$ norm, and $`\mathcal W_f(V)`$ for the complex linear span of the finite Heisenberg translates of its vacuum in $`\mathcal S(V)`$.

We write $`\mathrm{ev}_i`$ for the complex-linear map

```math
\mathcal S\bigl(\mathrm{Hom}(Y_{2i+1},Y_{2i}^{-}\oplus Y_{2i+2})\bigr)
\longrightarrow
\mathcal W_f\bigl(\mathrm{Hom}(I_{X_{2i}},I_{X_{2i+1}})\bigr)
\otimes_{\mathbb C}
\mathcal W_f\bigl(\mathrm{Hom}(I_{X_{2i+1}},I_{X_{2i+2}})\bigr)
```

given by

```math
\mathrm{ev}_i=
\begin{cases}
\mathrm{ev}_{\mathsf A^{\mathrm{mid}}_i}, & i<\rho,\\
\mathrm{ev}_{\mathsf A^{\mathrm{last}}_\pi}, & i=\rho,\\
0, & i>\rho,
\end{cases}
```

where $`\mathrm{ev}_{\mathsf A}`$ is the [finite evaluation](grh_arrow_pair_fin_eval.md) of an arrow pair $`\mathsf A`$. The third branch is the zero linear map between the displayed spaces. In the first branch, $`\mathsf A^{\mathrm{mid}}_i`$ is the [arrow pair removing the middle hyperbolic plane](grh_middle_pair.md) on the [chosen gradings](grh_grading_y.md) $`\mathcal Y_{2i},\mathcal Y_{2i+1},\mathcal Y_{2i+2}`$, in that order. Their string lengths are $`\ell,\ell-1,\ell-2`$ for $`\ell=2(\rho-i)+1\ge 3`$. All three use the level $`N`$ viewed in $`E`$ and the grading constant $`c=-\bigl(j\cdot((g_0g_1)\varpi)\bigr)^{-1}`$, where $`j\in E`$ is the distinguished field element of the [Weil datum](grh_weil_data.md), $`g_0,g_1`$ are the two primes of $`D`$, and $`\varpi`$ is the specified generator of the different. The middle vectors $`z,z''`$ of the two outer strings span the one hyperbolic plane removed by the splitting. Its ordered inclusion columns are $`(z-z'')/(2N)`$ and $`z+z''`$. The remaining grade-zero columns are the basis vectors of the standard summands indexed by $`X_{2i}`$ and $`X_{2i+2}`$. The group embedding on the right standard space is the identity. The sole plane index maps to the grade-one vector of the middle string at zero-based index $`\lfloor(\ell-2)/2\rfloor`$.

In the second branch, $`2i+2=m`$. The pair $`\mathsf A^{\mathrm{last}}_\pi`$ is the [arrow pair for a string of length one](grh_last_pair.md) on $`\mathcal Y_{2i},\mathcal Y_{2i+1}`$ and the [terminal grading](grh_last_grading.md) $`\mathcal Y_m`$. The string lengths are $`1,0,0`$, with subtraction of string lengths in $`\mathbb N`$ truncated at zero. The last grading has constant $`1`$ and uses the chosen bijection from the basis indices of $`Y_m`$ to the [initial basis indices](grh_init_index.md) $`\mathrm{Fin}(n_m-1)`$ of $`X_m`$. There are zero hyperbolic planes. The inclusion column for the adjoined last basis vector of $`X_m`$ is $`z/\pi`$ in the first summand of $`Y_{2i}^{-}\oplus Y_m`$, where $`z`$ is the sole string vector of $`Y_{2i}`$ and $`\pi`$ is the chosen algebraic integer satisfying $`\pi\bar\pi=N`$. The group on the initial indices acts on those indices and fixes the adjoined coordinate. Both pairs have odd first string length, equal first and second grading constants, and even sum of the two outer dimensions.

For either active pair $`\mathsf A`$ on gradings $`\mathcal Y,\mathcal Y',\mathcal Y''`$ of $`V,V',V''`$, put $`H=\mathrm{Hom}(V',V^-\oplus V'')`$. Let $`b_{\mathsf A}=\mathbf t_{\mathcal Y,\mathcal Y',\mathcal Y''}`$ be the [rescaled finite coordinates of the stacked map](grh_stacked_t_fin.md), obtained by stacking the form adjoint of the first arrow above the second arrow, expressing the matrix in the frame coordinates of $`H`$, taking its finite component, and multiplying by the inverse of the Weil finite idele $`\alpha`$. The [splitting](grh_arrow_pair_splitting.md) $`\Sigma_{\mathsf A}`$ of the pair first removes the maps of nonzero degree and then the maps into the hyperbolic planes of the grade-zero part. The space left by the splitting is $`\mathrm{Hom}(I_{X_{2i+1}},I_{X_{2i}}^{-}\oplus I_{X_{2i+2}})`$. In this notation the defining composition is

```math
\mathrm{ev}_{\mathsf A}(f)=L_i\!\left(Z^{\mathrm{fin}}_{\Sigma_{\mathsf A}}\bigl(\varrho_f(b_{\mathsf A})f\bigr)\right).
```

The first operator is the [finite Heisenberg operator](grh_fin_heis_op.md) $`\varrho_f`$ of $`H`$ at $`b_{\mathsf A}`$, including its standard-lattice semicharacter factor. The second operator, the [finite zero-term map](grh_zero_term_fin.md) $`Z^{\mathrm{fin}}_{\Sigma_{\mathsf A}}`$, forms the integrated tensor of its input with the Fock vacuum moved by the real Weil action of the block unitary element obtained from the chosen real element adapted to $`\Sigma_{\mathsf A}`$. It then applies the splitting's zero-term map. The final operator $`L_i`$ is a specific chosen left inverse of the [arrow tensor map](grh_arrow_tensor.md) $`\star_\otimes`$ for the standard spaces $`I_{X_{2i}},I_{X_{2i+1}},I_{X_{2i+2}}`$. Here $`\star_\otimes`$ is induced by the bilinear arrow product from the ordered tensor product of finite parts displayed above into the vacuum model of the space left by the splitting.

## Formalization

[Pinned Lean declaration](https://github.com/lsernau/grh-lean/blob/72fead102f663d5c7a407964a13dc0cf9d977207/grh-compact/src/New/Seesaw/GradingsOfY.lean#L206-L209)

```lean
/-- The finite evaluation `ArrowPair.finEval` of the pair of arrows Y_{2i} → Y_{2i+1} → Y_{2i+2}:
for the middle pair if i < ϱ, the last pair if i = ϱ, and 0 beyond. -/
def Data.pairEvalY i := by refine if _ : i < D.ϱ then (middlePair (D.gradingY (2 * i))
  (D.gradingY (2 * i + 1)) (D.gradingY (2 * i + 2)) ?_ ?_ ?_).finEval else if _ : D.ϱ =
  i then (lastPair (D.gradingY _) (D.gradingY _) (D.lastGrading ?_) ?_ ?_
  congr($D.π_mul_star) ?_).finEval else 0 <;> (try simp [gradingY]) <;> grind
```
