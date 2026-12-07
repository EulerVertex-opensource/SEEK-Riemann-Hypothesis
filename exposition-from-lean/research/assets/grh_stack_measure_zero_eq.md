---
type: lemma
title: "Factorization of the stack measure starting at floor zero"
status: draft
source:
  kind: note
depends_on: [grh_desc_conv_succ, grh_asc_conv_heisenberg_measure_succ, grh_mconv_comm_of_ae, grh_ae_floor_measure_mem, grh_asc_conv_heisenberg_measure_dirac_comm]
uses_definitions: [grh_stack_measure, grh_asc_conv, grh_heisenberg_measure, grh_desc_conv, grh_floor_measure, grh_place_2, grh_split_gram, grh_level_2]
tags: [lean, lean-source-deps, grh-lean, native]
formal:
  system: lean4
  decl: "Level.stackMeasure_zero_eq"
  module: "New.RealPlace.LevelGauge"
  repo: "https://github.com/lsernau/grh-lean"
  rev: "72fead102f663d5c7a407964a13dc0cf9d977207"
  file: "New/RealPlace/LevelGauge.lean"
  lines: "193-196"
  statement_hash: "28522aceb936"
  proof_hash: "f1ddb8d3d37e"
---

## Statement

Let $`A`$ be a commutative ring with involution, equipped with a topology, a measure space structure, and a [place structure](../definitions/grh_place_2.md) $`P`$. Let $`\iota`$ be a finite index type, let $`\mathfrak s`$ be a shape, let $`T`$ be a form of shape $`\mathfrak s`$ over $`A`$, and let $`m\in\mathbb N`$. Assume that the [split Gram matrix](../definitions/grh_split_gram.md) $`J_T`$ is Hermitian and invertible. For every $`j\in\mathbb N`$ and every [level](../definitions/grh_level_2.md) $`F\in\mathcal L(\iota,T,m)`$, write $`\eta_\ell`$ for the [Heisenberg measure](../definitions/grh_heisenberg_measure.md) associated with $`P`$ and $`T`$ and $`\theta_\ell`$ for the [floor measure](../definitions/grh_floor_measure.md) of $`F`$ at $`\ell`$. These are measures on the unitary group $`U(J_T)`$. With $`*`$ denoting measure convolution on this group, the [stack measure](../definitions/grh_stack_measure.md) $`\mathsf m_{0,j}`$ of $`F`$ satisfies

```math
\mathsf m_{0,j}
=(\eta_0*\cdots*\eta_{j-1})*(\theta_{j-1}*\cdots*\theta_0).
```

By definition, the left-hand side is the [descending convolution](../definitions/grh_desc_conv.md) $`(\eta_{j-1}*\theta_{j-1})*\cdots*(\eta_0*\theta_0)`$. Each empty convolution is the Dirac measure $`\delta_1`$ at the group identity. The formula holds for all $`j`$, including indices beyond the hyperbolic range, where $`\eta_\ell=\delta_1`$ for $`\ell\ge\varrho`$, the number of hyperbolic planes of $`\mathfrak s`$.

## Proof

Fix the ambient data and a level $`F`$. Write $`E_j`$ for the [ascending convolution](../definitions/grh_asc_conv.md) of the first $`j`$ Heisenberg measures, $`D_j`$ for the descending convolution of the first $`j`$ floor measures, and $`M_j=\mathsf m_{0,j}`$.

The measures used below are s-finite. The place measures on $`A`$ and on its closed additive subgroup of skew elements are Haar measures on locally compact second-countable groups. A countable compact cover gives s-finiteness, which is preserved by finite products and pushforwards. This applies to the Heisenberg measures. The Weyl laws use pushforwards of a Haar measure weighted by a nonnegative density. Such a weighted measure is s-finite, since one can write the Haar measure as a countable sum of finite measures and the density as a countable sum of bounded nonnegative functions. The remaining floor measures are the s-finite measure fields of $`F`$ or the Dirac measure at the identity. Convolution preserves s-finiteness because it is the pushforward of a product under group multiplication. These facts give the s-finiteness needed for the descending recursion, associativity, and the almost-everywhere commutation lemma.

At $`j=0`$, the definitions give $`M_0=E_0=D_0=\delta_1`$. Convolution by $`\delta_1`$ is the identity because multiplication by the group identity fixes every point. Thus $`M_0=E_0*D_0`$.

Suppose $`M_j=E_j*D_j`$. Applying the [successor identity for descending convolution](grh_desc_conv_succ.md) to the stack factors and to the floor measures gives

```math
M_{j+1}=(\eta_j*\theta_j)*M_j,
\qquad D_{j+1}=\theta_j*D_j.
```

By [almost-everywhere membership in the floor subgroup](grh_ae_floor_measure_mem.md), $`\theta_j`$-almost every $`s`$ belongs to the subgroup $`H_j`$ fixing the basis below floor $`j`$. For every $`s`$ in this subgroup, [Dirac measures at floor subgroup elements commute with the ascending Heisenberg convolution](grh_asc_conv_heisenberg_measure_dirac_comm.md), so $`\delta_s*E_j=E_j*\delta_s`$. Hence this equality holds for $`\theta_j`$-almost every $`s`$, and since [convolution commutes under almost-everywhere commutation with Dirac measures](grh_mconv_comm_of_ae.md), $`\theta_j*E_j=E_j*\theta_j`$. The successor identity [convolving the last Heisenberg measure on the left](grh_asc_conv_heisenberg_measure_succ.md) also gives $`E_{j+1}=\eta_j*E_j`$. Substituting the induction hypothesis, reassociating, and using these identities yields

```math
\begin{aligned}
M_{j+1}
&=(\eta_j*\theta_j)*(E_j*D_j)\\
&=\eta_j*((\theta_j*E_j)*D_j)\\
&=\eta_j*((E_j*\theta_j)*D_j)\\
&=(\eta_j*E_j)*(\theta_j*D_j)\\
&=E_{j+1}*D_{j+1}.
\end{aligned}
```

Induction proves the identity for every $`j\in\mathbb N`$.

## Formalization

[Pinned Lean declaration](https://github.com/lsernau/grh-lean/blob/72fead102f663d5c7a407964a13dc0cf9d977207/grh-compact/src/New/RealPlace/LevelGauge.lean#L193-L196)

```lean
/-- The measure 𝗆_j = (η_{j−1}∗θ_{j−1}) ∗ ⋯ ∗ (η₀∗θ₀) equals η_{<j} ∗ θ_{[0,j−1]}, where
θ_{[0,j−1]} = θ_{j−1} ∗ ⋯ ∗ θ₀. -/
lemma stackMeasure_zero_eq : F.stackMeasure 0 j =
  ascConv heisenbergMeasure j ∗ₘ descConv F.floorMeasure 0 j := j.rec (by simp! [descConv])
  (by grind [descConv_succ, ascConv_heisenbergMeasure_succ, _=_ mconv_assoc,
  mconv_comm_of_ae (F.ae_floorMeasure_mem.mono ascConv_heisenbergMeasure_dirac_comm)])
```
