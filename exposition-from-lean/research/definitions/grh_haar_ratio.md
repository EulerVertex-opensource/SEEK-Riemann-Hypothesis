---
type: definition
title: "Chosen Haar Scaling Factor for the Complex Level"
status: draft
depends_on: [grh_shape_2, grh_real_place_sizes, grh_haar_u, grh_group_measure, grh_stack_measure, grh_heisenberg_measure, grh_floor_measure, grh_real_place_sizes_gauge, grh_cell_law]
tags: [lean, lean-source-deps, grh-lean, native]
formal:
  system: lean4
  decl: "RealPlaceSizes.haarRatio"
  module: "New.RealPlace.ComplexGauge"
  repo: "https://github.com/lsernau/grh-lean"
  rev: "72fead102f663d5c7a407964a13dc0cf9d977207"
  file: "New/RealPlace/ComplexGauge.lean"
  lines: "45-46"
  statement_hash: "59d987acc4e8"
  proof_hash: "09fa547e2b99"
uses_definitions: [grh_real_place_sizes_gauge, grh_cell_law]
---

## Statement

Let $`\mathfrak{s}=(\varrho,\kappa,k_0)`$ be a [shape](grh_shape_2.md), where $`\varrho\in\mathbb N`$ counts the hyperbolic planes, $`\kappa`$ is a finite index set, and $`k_0\in\kappa`$. Set $`n=\varrho+1`$, $`k=|\kappa|`$, and $`r=2\varrho+k+1`$. Given $`\rho,b\in\mathbb R`$ and $`s\in\mathbb N`$, assume the seven [numerical size conditions at a real place](grh_real_place_sizes.md):

```math
\rho=b^{6n+2},\qquad 8r\le\rho,\qquad k=s+3n+2,\qquad 10^9n^3< s,\qquad n^7\le k,\qquad 10^8\le\varrho,\qquad 2\le b.
```

Here $`r`$ is viewed as a real number in the inequality with $`\rho`$. Let $`J_1`$ be the complex Gram matrix on the disjoint union of two copies of $`\{0,\ldots,\varrho-1\}`$ and the middle index set $`\kappa\sqcup\{z\}`$. Identity blocks pair the two outer copies, the middle block is $`\mathrm{diag}(I_\kappa,-1)`$, and the remaining blocks are zero. Write $`G_1=\{g\in\mathrm{GL}_r(\mathbb C):g^*J_1g=J_1\}`$. Let $`\mu`$ be the fixed Haar measure on $`G_1`$, the [Cayley-chart measure](grh_haar_u.md) $`d\mu_{J_1}`$. Take $`L_{\mathbb C}`$ to be the complex level in the [closed-disk gauge construction](grh_real_place_sizes_gauge.md), with $`R=\rho`$ so that $`\rho\le R`$. Its last floor measure $`\theta_{\varrho+1}=\mu_H`$ is the image of Haar probability on $`U(\mathbb C^\kappa)`$ under the embedding that acts as the identity off $`\mathbb C^\kappa`$. The identity form on $`\mathbb C^\kappa`$ gives this [probability normalization](../assets/grh_is_probability_measure_haar_u.md). At the preceding floor, $`\theta_\varrho=\omega^{\mathrm{cell}}_\varrho*\mu_H`$, where $`\omega^{\mathrm{cell}}_\varrho`$ is the [cell law](grh_cell_law.md) at $`\varrho`$. Let $`\mathsf M=\mathsf m_{0,\varrho+2}`$ be its [group measure](grh_group_measure.md), the [descending convolution](grh_stack_measure.md) of the factors $`\eta_a*\theta_a`$ in descending order from $`a=\varrho+1`$ to $`a=0`$, where $`\eta_a`$ is the [Heisenberg measure](grh_heisenberg_measure.md) at floor $`a`$ and $`\theta_a`$ is the [floor measure](grh_floor_measure.md) of $`L_{\mathbb C}`$ at floor $`a`$.

Each $`\theta_a`$ is s-finite by [part 1 for the floor measures of a level](../assets/grh_level_gauge_measure_sfinite_and_right_invariant.md) applied to $`L_{\mathbb C}`$. Each $`\eta_a`$ is s-finite by [part 3 for the Heisenberg measures](../assets/grh_big_cell_measurable_and_conv_sfinite.md), since $`J_1`$ is Hermitian and invertible. Thus each convolution $`\eta_a*\theta_a`$ is s-finite, and part 6 of the same result gives s-finiteness of their descending convolution $`\mathsf M`$. As the full group measure of $`L_{\mathbb C}`$, $`\mathsf M`$ is [right invariant](../assets/grh_is_mul_right_invariant_group_measure.md).

Since $`J_1^*=J_1`$ and $`J_1^2=I`$, $`\mu`$ is a [left Haar measure](../assets/grh_is_haar_measure_haar_u.md). For every $`h\in G_1`$, right translation $`g\mapsto gh`$ is a bijection and $`h^*J_1h=J_1`$, so [measure preservation under matrix multiplication](../assets/grh_measure_preserving_haar_u.md) gives right invariance of $`\mu`$. On the second-countable locally compact group $`G_1`$, the proportionality theorem for s-finite right-invariant measures therefore supplies a scalar relating $`\mathsf M`$ to $`\mu`$. We write $`\lambda_{\mathrm{Haar}}\in[0,\infty]`$ for a chosen such scalar, so that

```math
\mathsf M=\lambda_{\mathrm{Haar}}\cdot\mu.
```

The scalar multiplication uses extended nonnegative arithmetic, with $`0\cdot\infty=\infty\cdot 0=0`$.

## Formalization

[Pinned Lean declaration](https://github.com/lsernau/grh-lean/blob/72fead102f663d5c7a407964a13dc0cf9d977207/grh-compact/src/New/RealPlace/ComplexGauge.lean#L45-L46)

```lean
/-- A chosen constant λ in [0, ∞] such that the measure 𝖬 of the level at ℂ is λ times the Haar
measure of G₁. -/
noncomputable def RealPlaceSizes.haarRatio :=
  (exists_eq_smul_haar volume hF.complexLevel.isMulRightInvariant_groupMeasure).choose
```
