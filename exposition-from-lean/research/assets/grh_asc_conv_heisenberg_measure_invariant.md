---
type: lemma
title: "Two-sided invariance of ascending Heisenberg convolutions"
status: draft
source:
  kind: note
depends_on: [grh_unipotent_below_induction, grh_asc_conv_heisenberg_measure_succ, grh_heisenberg_measure_mconv_dirac]
uses_definitions: [grh_asc_conv, grh_heisenberg_measure, grh_place_2, grh_split_gram, grh_fi_level, grh_floor_of, grh_heisenberg_elem, grh_trace_one_2, grh_floor_unipotent]
tags: [lean, lean-source-deps, grh-lean, native]
formal:
  system: lean4
  decl: "ascConv_heisenbergMeasure_invariant"
  module: "Lib.DiscreteSeries.Bruhat.BigCell"
  repo: "https://github.com/lsernau/grh-lean"
  rev: "72fead102f663d5c7a407964a13dc0cf9d977207"
  file: "Lib/DiscreteSeries/Bruhat/BigCell.lean"
  lines: "455-458"
  statement_hash: "4d9580cc5597"
  proof_hash: "5fac8ccaafe3"
---

## Statement

Let $`A`$ be a commutative ring with involution, equipped with a topology, a measure-space structure, and a [place structure](../definitions/grh_place_2.md) $`P`$ for these data. Let $`\mathfrak{s}=(\rho,\kappa,k_0)`$ be a shape, with $`\rho\in\mathbb N`$, $`\kappa`$ a finite index set, and $`k_0\in\kappa`$. Let $`T`$ be a matrix over $`A`$ indexed by $`\kappa\sqcup\{z\}`$. Write $`J_T`$ for the [split Gram matrix](../definitions/grh_split_gram.md) with $`T`$ in the middle block and identity blocks pairing the two copies of $`\{0,\ldots,\rho-1\}`$. Set $`U(J_T)=\{g\in\mathrm{GL}(A):g^*J_Tg=J_T\}`$ on this full index set, where $`g^*`$ denotes conjugate transpose.

For $`j\in\mathbb N`$, let $`\mathcal N_{< j}`$ be the block-unipotent subgroup below floor $`j`$: the subgroup of $`U(J_T)`$ consisting of block upper unitriangular matrices for the level assignment that gives a basis index $`i`$ its [level](../definitions/grh_fi_level.md) $`\mathrm{lev}(i)`$ when $`\mathrm{fl}(i)< j`$, for the [floor](../definitions/grh_floor_of.md) $`\mathrm{fl}`$, and gives it level $`\rho`$ otherwise. For every $`j\in\mathbb N`$ and every $`s\in U(J_T)`$, assume that $`J_T`$ is Hermitian and invertible. If $`s\in\mathcal N_{< j}`$, then, with $`\alpha_j=\eta_0\ast_m\cdots\ast_m\eta_{j-1}`$ the [ascending convolution](../definitions/grh_asc_conv.md) of the [Heisenberg measures](../definitions/grh_heisenberg_measure.md) $`\eta_\ell`$, one has

```math
\alpha_j*\delta_s=\alpha_j\qquad\text{and}\qquad\delta_s*\alpha_j=\alpha_j.
```

Here $`*`$ is convolution of measures on $`U(J_T)`$, $`\delta_s`$ is the Dirac measure at $`s`$, and $`\alpha_0=\delta_1`$, $`\alpha_{j+1}=\alpha_j*\eta_j`$. For $`\ell<\rho`$, the measure $`\eta_\ell`$ is the pushforward of coordinate volume times $`\mathrm{vol}_{A^-}`$ by the floor-$`\ell`$ [Heisenberg element](../definitions/grh_heisenberg_elem.md) map $`\nu_\ell`$. The coordinate vectors are indexed by the basis indices $`i`$ satisfying $`\ell+1\leq\mathrm{fl}(i)`$, and the skew coordinate lies in $`\{\beta\in A:\beta^*=-\beta\}`$. For $`\ell\geq\rho`$, set $`\eta_\ell=\delta_1`$.

## Proof

Let $`C(j,u)`$ denote the conjunction $`\alpha_j*\delta_u=\alpha_j`$ and $`\delta_u*\alpha_j=\alpha_j`$. The place structure supplies a [trace-one element](../definitions/grh_trace_one_2.md). Thus [induction on the unipotent subgroups below each floor](grh_unipotent_below_induction.md) reduces the proof to $`C(0,1)`$ and the implication from $`C(j,\omega)`$ to $`C(j+1,\gamma\omega)`$ for each $`\gamma`$ in the [floor unipotent subgroup](../definitions/grh_floor_unipotent.md) $`\mathcal N_j`$ and $`\omega\in U(J_T)`$. At $`j=0`$, both equalities are $`\delta_1*\delta_1=\delta_1`$, since the convolution of two Dirac measures is the Dirac measure at the product of their points.

Fix $`j`$, $`\gamma`$ and $`\omega`$ in the induction step. Write $`\alpha=\alpha_j`$ and $`\eta=\eta_j`$. By the definition of the ascending convolution and the fact that [the last Heisenberg measure can be convolved on the left](grh_asc_conv_heisenberg_measure_succ.md), respectively,

```math
\alpha_{j+1}=\alpha*\eta=\eta*\alpha.
```

The [two-sided Dirac convolution invariance of the Heisenberg measure](grh_heisenberg_measure_mconv_dirac.md) gives $`\eta*\delta_\gamma=\eta`$ and $`\delta_\gamma*\eta=\eta`$. The induction hypothesis gives $`\alpha*\delta_\omega=\alpha`$ and $`\delta_\omega*\alpha=\alpha`$. The Dirac product rule gives $`\delta_{\gamma\omega}=\delta_\gamma*\delta_\omega`$. The Heisenberg measures and their ascending convolutions are s-finite, and Dirac measures are finite. Multiplication on $`U(J_T)`$ is measurable since it is continuous in the matrix topology and $`U(J_T)`$ carries its Borel measurable structure. We can therefore use associativity of convolution to regroup the following products.

For right convolution, use the order $`\alpha*\eta`$ to absorb $`\delta_\gamma`$, then the order $`\eta*\alpha`$ to absorb $`\delta_\omega`$:

```math
\begin{aligned}
\alpha_{j+1}*\delta_{\gamma\omega}
 &= \alpha*(\eta*\delta_\gamma)*\delta_\omega \\
 &= (\alpha*\eta)*\delta_\omega \\
 &= \eta*(\alpha*\delta_\omega) \\
 &= \eta*\alpha=\alpha_{j+1}.
\end{aligned}
```

For left convolution, use the order $`\alpha*\eta`$ to absorb $`\delta_\omega`$, then the order $`\eta*\alpha`$ to absorb $`\delta_\gamma`$:

```math
\begin{aligned}
\delta_{\gamma\omega}*\alpha_{j+1}
 &= \delta_\gamma*(\delta_\omega*\alpha)*\eta \\
 &= \delta_\gamma*(\alpha*\eta) \\
 &= (\delta_\gamma*\eta)*\alpha \\
 &= \eta*\alpha=\alpha_{j+1}.
\end{aligned}
```

This proves $`C(j+1,\gamma\omega)`$ and completes the induction.


## Formalization

[Pinned Lean declaration](https://github.com/lsernau/grh-lean/blob/72fead102f663d5c7a407964a13dc0cf9d977207/grh-compact/src/Lib/DiscreteSeries/Bruhat/BigCell.lean#L455-L458)

```lean
lemma ascConv_heisenbergMeasure_invariant : s ∈ unipotentBelow
  j → let α := ascConv heisenbergMeasure j; α ∗ₘ dirac s = α ∧ dirac s ∗ₘ α = α := by
  apply unipotentBelow_induction; simp; grind [ascConv, ascConv_heisenbergMeasure_succ,
    _=_ mconv_assoc, =_ dirac_mconv_dirac, → heisenbergMeasure_mconv_dirac]
```
