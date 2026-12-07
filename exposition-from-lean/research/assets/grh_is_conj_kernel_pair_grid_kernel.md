---
type: lemma
title: "The two kernels at a bounded grid node are conjugate cusp kernels"
status: draft
source:
  kind: note
depends_on: [grh_is_conj_kernel_pair_kernel_pair, grh_has_gap_grid_param, grh_card_grid_index_le, grh_le_of_has_log_bound, grh_has_log_bound_scales, grh_has_log_bound_rules, grh_card_grid_index]
uses_definitions: [grh_is_conj_kernel_pair, grh_grid_kernel, grh_gap_threshold, grh_parameters_2, grh_data_2, grh_grid_index, grh_grid_signs, grh_is_cusp_kernel, grh_data_h, grh_grid_param, grh_data_n, grh_has_large_gap, grh_data_k, grh_formalization_conventions]
tags: [lean, lean-source-deps, grh-lean, native]
formal:
  system: lean4
  decl: "Data.isConjKernelPair_gridKernel"
  module: "New.Seesaw.PairTensorData"
  repo: "https://github.com/lsernau/grh-lean"
  rev: "72fead102f663d5c7a407964a13dc0cf9d977207"
  file: "New/Seesaw/PairTensorData.lean"
  lines: "115-117"
  statement_hash: "464a34baa493"
  proof_hash: "685566fd1f13"
---

## Statement

Let $`P`$ be an [admissible parameter pair](../definitions/grh_parameters_2.md) and $`D`$ an [admissible datum](../definitions/grh_data_2.md) over $`P`$, with CM field $`E`$ and number of theta lifts $`m`$. For every $`z\in\{\mathrm{false},\mathrm{true}\}`$ and $`i,j\in\mathbb N`$ with $`i\le m`$ and $`j\le m`$, let $`I=I_z(i,j)`$ be the [index set of the grid node](../definitions/grh_grid_index.md) and $`\varepsilon=\epsilon^{0}_{z,i,j}\colon I\to\{\pm1\}`$ its offset-zero [sign function](../definitions/grh_grid_signs.md). Write $`G_\infty=\prod_{w\mid\infty}U(\mathrm{diag}\varepsilon)`$, with one factor for each infinite place of $`E`$. For each $`d\in\{\mathrm{false},\mathrm{true}\}`$, let $`K_d\colon G_\infty\to\mathbb C`$ be the member $`d`$ of the pair $`(e^{+}_z(i,j),e^{-}_z(i,j))`$ of [archimedean kernels at the grid node](../definitions/grh_grid_kernel.md), so that $`K_{\mathrm{false}}=e^{+}_z(i,j)`$ and $`K_{\mathrm{true}}=e^{-}_z(i,j)`$. Then $`K_d`$ is a [cusp kernel](../definitions/grh_is_cusp_kernel.md) of order zero, and $`K_{\neg d}(g)=\overline{K_d(g)}`$ for every $`g\in G_\infty`$.

## Proof

Put $`L=\log x`$, $`L_1=\log x_1`$, and $`B=\log b`$, where $`x,x_1,b`$ are the scales of $`D`$, and let $`H`$ be the [gap](../definitions/grh_data_h.md) of $`D`$. By the [Harish–Chandra gap at a grid node](grh_has_gap_grid_param.md), the [doubled Harish-Chandra parameter](../definitions/grh_grid_param.md) $`\ell_w=l^{0}_{z,i,j}(w)`$ has gap $`H`$ for every infinite place $`w`$ of $`E`$. The side condition of that lemma holds because the offset is zero.

We compare $`H`$ with the large-gap threshold $`500|I|^3`$ for order zero. The [size bound for grid index sets](grh_card_grid_index_le.md) gives $`|I|\le 2n_m`$, where $`n_m`$ is the [rank at stage](../definitions/grh_data_n.md) $`m`$. Put $`N=n_m`$ and view the cardinalities and $`H`$ as real numbers in the following estimates. The [rank and gap bounds, parts 13 and 17](grh_has_log_bound_scales.md), apply to the admissible datum $`D`$. For the upper bound on $`N`$, admissibility gives $`0\le s\le32L`$, $`m\le2\exp(L/2)`$, and $`r\le3\exp(5L)`$, where $`s`$ is the tower exponent and $`r`$ is the row rank. The [rank](../definitions/grh_data_k.md) $`k`$ satisfies $`k\le r+1`$ by item 7 of the [total-function conventions](../definitions/grh_formalization_conventions.md). Since $`L\ge0`$, we have $`k\le4\exp(5L)`$ and $`5r+1\le16\exp(5L)`$. Thus
```math
N=k+m(5r+1)\le4\exp(5L)+32\exp(5.5L)\le36\exp(5.5L)\le\exp(5.5L+12).
```
For the lower bound on $`H`$, admissibility gives $`r\ge\exp(5L)`$, so $`H=2r^8\ge r^8\ge\exp(40L)`$.

By the [arithmetic rules for logarithmic bounds](grh_has_log_bound_rules.md), part 2 gives upper exponents $`2`$ and $`500`$ for the numerals $`2`$ and $`500`$. Part 5 adds the exponents for each product, part 10 triples the exponent for the cube, and part 12 transfers the product bound to the cast of $`2n_m`$. Consequently,

```math
500|I|^3\le 500(2N)^3\le \exp\bigl(500+3(2+5.5L+12)\bigr)=\exp(542+16.5L).
```

To compare the exponents, the power condition $`s=22(e+1)`$ for some $`e\in\mathbb N`$ gives $`s\ge22`$, so the bound $`s\le 32\log x`$ implies $`L\ge22/32`$. The scale inequalities give $`L_1\ge 10^6L\ge 687500>\exp(1)`$ and $`L\ge 100\log B\ge600\log L_1`$. Thus $`L>600`$, which gives $`542+16.5L<40L`$. With upper exponent $`542+16.5L`$ for the nonnegative quantity $`500(2N)^3`$ and lower exponent $`40L`$ for $`H`$, the [weak comparison of logarithmic bounds](grh_le_of_has_log_bound.md) gives $`500(2N)^3\le H`$. The grid size bound then gives $`500|I|^3\le H`$.

At each place, lower the gap from $`H`$ to $`500|I|^3`$. This retains injectivity and parity and weakens the separation bound for coordinates of opposite signs. By the definition of a [large gap](../definitions/grh_has_large_gap.md), each $`\ell_w`$ therefore has large gap of order zero. The [grid cardinality formula](grh_card_grid_index.md) gives $`|I|\ge r>0`$ for the given $`D,z,i,j`$, so $`I`$ is nonempty. Apply the [conjugate pair of archimedean cusp kernels from large-gap parameters](grh_is_conj_kernel_pair_kernel_pair.md) with the choice of sign switch set to false, so that its hypothesis uses $`\ell_w`$ itself at every place. It shows that the pair constructed from $`(\ell_w)_w`$ and $`\varepsilon`$ is a [conjugate kernel pair](../definitions/grh_is_conj_kernel_pair.md), and this pair is $`(e^{+}_z(i,j),e^{-}_z(i,j))`$ by definition. Unfolding the definition of a conjugate kernel pair gives the order-zero cusp kernel property and the pointwise conjugation identity for both Boolean values.

## Formalization

[Pinned Lean declaration](https://github.com/lsernau/grh-lean/blob/72fead102f663d5c7a407964a13dc0cf9d977207/grh-compact/src/New/Seesaw/PairTensorData.lean#L115-L117)

```lean
lemma isConjKernelPair_gridKernel (h : i ≤ D.m ∧ j ≤ D.m) : IsConjKernelPair (D.gridKernel z i j) :=
  isConjKernelPair_kernelPair (d := false) (D.hasGap_gridParam · .. |>.mono
  (by grw [gapThreshold, card_gridIndex_le _ h]; simpa using D.le_of_hasLogBound))
```
