---
type: definition
title: "Bilinear period pairing at the diagonal grid nodes"
status: draft
depends_on: [grh_period_pairing, grh_grid_diag_equiv, grh_grid_modulus, grh_grid_form, grh_data_2, grh_m_fold_twist, grh_grid_space, grh_grid_signs, grh_grid_kernel, grh_modulus_generator, grh_moderate_weight, grh_is_conj_kernel_pair, grh_space_quot_measure]
tags: [lean, lean-source-deps, grh-lean, native]
formal:
  system: lean4
  decl: "Data.diagonalPeriodForm"
  module: "New.Exchange.GridMove"
  repo: "https://github.com/lsernau/grh-lean"
  rev: "72fead102f663d5c7a407964a13dc0cf9d977207"
  file: "New/Exchange/GridMove.lean"
  lines: "118-121"
  statement_hash: "59c01b9dc535"
  proof_hash: "41cf0077d237"
uses_definitions: [grh_parameters_alpha, grh_flip_scalar]
---

## Statement

Let $`P`$ be a parameter datum and $`D`$ [admissible data](grh_data_2.md) for $`P`$. Write $`E`$ for the CM field of $`D`$ and $`m`$ for its number of theta lifts. For each $`j\in\mathbb N`$ with $`j\le m`$, each $`m`$-fold [twist](grh_m_fold_twist.md) $`\vartheta_1`$ of $`D`$, and each $`g\in G_\infty(T)`$, the diagonal period form $`\langle\cdot,\cdot\rangle^{\mathrm{diag}}_{j,g}`$ (for $`\vartheta_1`$) is a complex bilinear pairing

```math
\mathcal F_{\mathrm{false}}(j,j)\times \mathcal F_{\mathrm{true}}(j,j)\longrightarrow\mathbb C
```

on the [spaces of forms at the grid nodes](grh_grid_form.md) $`(\mathrm{false},j,j)`$ and $`(\mathrm{true},j,j)`$, where $`S=V_{\mathrm{false}}(j,j)`$, which is $`V_{j,j}`$, and $`T=V_{\mathrm{true}}(j,j)`$, which is $`Z_{j,j}`$, are the offset-zero [Hermitian spaces at these grid nodes](grh_grid_space.md). Here $`G_\infty(T)`$ has one copy of the complex unitary group for the diagonal [signs](grh_grid_signs.md) $`\epsilon^{0}_{\mathrm{true},j,j}`$ at each infinite place of $`E`$. The two form spaces use the [archimedean kernels](grh_grid_kernel.md) $`e^-_{\mathrm{false}}(j,j)`$ and $`e^-_{\mathrm{true}}(j,j)`$, respectively. A form of kernel type $`e`$ on either space is a bounded automorphic function on its adelic group satisfying $`R(e)F=F`$ whenever $`e`$ is integrable, where $`R(e)`$ is archimedean convolution.

Let $`\mathfrak m_{\vartheta_1}`$ be the [grid modulus](grh_grid_modulus.md) of $`\vartheta_1`$. Let $`s`$ be the exponent of $`D`$. Since $`E=E(P,s)`$, its [chosen Weil datum](../assets/grh_gap_inst_weil_data_e.md) uses the [finite idele](grh_parameters_alpha.md) $`\alpha(P,s)`$. Put $`a=t_{\mathfrak m_{\vartheta_1}}\alpha(P,s)`$, where $`t_{\mathfrak m_{\vartheta_1}}`$ is the chosen [finite idelic generator](grh_modulus_generator.md) of the grid modulus. Let $`u=\overline a/a`$ be its [rank-one flip scalar](grh_flip_scalar.md). Let $`L`$ be the signed line of sign $`(-1)^j`$. The specified [coordinate bijection](grh_grid_diag_equiv.md) $`\sigma^{\mathrm{diag}}_j`$ carries the indices of $`S`$ together with the singleton index of $`L`$ to the indices of $`T`$. It preserves the signs by [the sign property of the diagonal grid bijection](../assets/grh_grid_diag_equiv_spec.md) applied to $`j\le m`$, and [the orthogonal sum decomposition at diagonal grid nodes](../assets/grh_grid_space_diag.md) identifies $`T`$ with the reindexing of $`S\oplus L`$ by $`\sigma^{\mathrm{diag}}_j`$. Define the continuous map $`J\colon G(S)\to G(T)`$ on the adelic groups by

```math
J(x)=\mathrm{reindex}_{\sigma^{\mathrm{diag}}_j}\!\bigl(x\oplus(1,u^j)\bigr).
```

The direct sum is block diagonal at the infinite and finite places, and reindexing relabels its rows and columns by $`\sigma^{\mathrm{diag}}_j`$. The rank-one factor has archimedean component $`1`$ and finite component $`u^j`$. At $`j=0`$ both components are identities and $`\sigma^{\mathrm{diag}}_0`$ is the identity on the sum index set.

The [moderate weight](grh_moderate_weight.md) used in the pairing consists of the constant continuous weight $`1`$, the continuous map $`J`$, the moderate-growth bound for the weight with coefficient $`1`$ and exponent $`0`$, and the bound $`\mathrm{ht}_T(J(x))\le \mathrm{ht}_S(x)\mathrm{ht}_L((1,u^j))`$ for every $`x\in G(S)`$. The last bound follows from [the invariance of heights under reindexing](../assets/grh_height_reindex.md) and [the bound for the height of a direct sum](../assets/grh_height_sum_le.md). The source kernel pair is a [conjugate pair of order-zero cusp kernels](grh_is_conj_kernel_pair.md), by [the conjugacy of the two kernels at a bounded grid node](../assets/grh_is_conj_kernel_pair_grid_kernel.md) applied to $`j\le m`$. This says that each Boolean component is a cusp kernel of order zero and the two components are complex conjugates.

For $`f\in\mathcal F_{\mathrm{false}}(j,j)`$ and $`F\in\mathcal F_{\mathrm{true}}(j,j)`$ the defining formula is

```math
\langle f,F\rangle^{\mathrm{diag}}_{j,g}
=\int_{G(S)} f(x)\,F\!\bigl(J(x)(g,1)\bigr)\,d\mu_S(x).
```

Here $`(g,1)`$ is the archimedean point embedded with finite component $`1`$, acting by right multiplication. The measure $`d\mu_S`$ is the [cutoff-weighted measure](grh_space_quot_measure.md) of $`S`$, the Haar measure on $`G(S)`$ weighted by the chosen cutoff for the arithmetic quotient. The integrand is integrable by [the integrability of a moderately weighted product of adelic forms](../assets/grh_integrable_moderate_mul_forms.md) with the specified kernel pair and moderate weight.


## Formalization

[Pinned Lean declaration](https://github.com/lsernau/grh-lean/blob/72fead102f663d5c7a407964a13dc0cf9d977207/grh-compact/src/New/Exchange/GridMove.lean#L118-L121)

```lean
/-- The bilinear period (f, F) ↦ ∫ f(x) F((x ⊕ u^j)g) dx over [U(V_{j,j})], for a real point g and
u = `Modulus.flipScalar` of `Data.gridModulus`. -/
@[simp] def diagonalPeriodForm h g := (Space.periodPairing (isConjKernelPair_gridKernel ⟨h, h⟩) ⟨1,
  ⟨fun x ↦ .reindex (D.gridDiagEquiv j) _ (.sum (x, 1, (gridModulus ϑ₁).flipScalar ^ j)), by
  fun_prop⟩, ⟨1, 0, by simp⟩, _, fun _ ↦ gridSpace_diag h ▸ (Space.height_reindex ..).trans_le
  (Space.height_sum_le ..)⟩ g : D.GridForm .. →ₗ[ℂ] GridForm .. →ₗ[ℂ] ℂ)
```
