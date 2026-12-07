---
type: lemma
title: "Transformation of the Bessel function under archimedean unipotent translation"
status: draft
source:
  kind: note
depends_on: [grh_adelic_to_inf_apply, grh_basis_scale_bessel_frame, grh_coe_kappa, grh_varpi_ne_zero, grh_basis_scale_ne_zero]
uses_definitions: [lib_standard_additive_character_adeles, grh_side_2, grh_bessel_fn, grh_adelic_to_inf, grh_std_add_char, grh_filling_g, grh_simple_root_sum, grh_unipotent_char, grh_adelic_to_fin, grh_a, grh_wave, grh_fi_level, grh_g_idele, grh_self_dual_char, grh_is_cut_pair, grh_is_bessel_function, grh_bessel_lattice_basis]
tags: [lean, lean-source-deps, grh-lean, native]
formal:
  system: lean4
  decl: "Filling.besselFn_adelicToInf_mul"
  module: "New.Filling.LevelBridge"
  repo: "https://github.com/lsernau/grh-lean"
  rev: "72fead102f663d5c7a407964a13dc0cf9d977207"
  file: "New/Filling/LevelBridge.lean"
  lines: "88-96"
  statement_hash: "19f8743f00c6"
  proof_hash: "8020b70c2708"
---

## Statement

Let $`E`$ be a CM number field with a chosen complex embedding $`\Phi_v`$ at each infinite place $`v`$. Fix a shape $`\mathfrak s`$ and a filling datum $`S`$ of that shape over $`E`$. Write $`g=g_0g_1`$ for the [product of the level primes](../definitions/grh_filling_g.md) and $`\varpi`$ for the different generator of $`S`$, with $`g\varpi`$ viewed in $`E`$. Let $`x\in G_S(\mathbb A_E)`$, the unitary group of the form with $`\varrho`$ hyperbolic pairs, identity on $`X_0`$, and Gram entry $`-N`$ at $`z`$. Fix a side $`t\in\{\mathrm{full},\mathrm{cut}\}`$, and assume $`x\in\mathcal U`$, the subgroup of block upper unitriangular elements for the [levels](../definitions/grh_fi_level.md) $`\mathrm{lev}`$. Then for every $`y\in\prod_{v\mid\infty}G_1`$,

```math
W_{S,t}\bigl(x_\infty\,y\bigr)
=\frac{\psi_E\bigl(\iota_E(-(g\varpi)^{-1})\,\sigma_T(x)\bigr)}{\chi_S\bigl(x_f\bigr)}\,W_{S,t}(y).
```

Here $`G_1`$ is the complex unitary group of the same form with Gram entry $`-1`$ at $`z`$. The [archimedean map](../definitions/grh_adelic_to_inf.md) $`x\mapsto x_\infty`$ evaluates at each infinite place and changes to the normalized basis, while the [finite map](../definitions/grh_adelic_to_fin.md) $`x\mapsto x_f`$ projects to the finite adeles and changes to the lattice basis. The map $`\iota_E`$ is the diagonal embedding into $`\mathbb A_E`$, $`\psi_E`$ is the [standard adelic additive character](../definitions/grh_std_add_char.md) viewed in $`\mathbb C`$, $`\chi_S`$ is the [unipotent character](../definitions/grh_unipotent_char.md) of $`S`$, and $`\sigma_T`$ is the [simple-root sum](../definitions/grh_simple_root_sum.md), which sums the entries immediately above the diagonal in the frame $`(e_1,\ldots,e_{\varrho},z)`$; here $`T`$ denotes the middle block of the form on whose unitary group it is evaluated. The function $`W_{S,t}`$, the [product of local Bessel coordinates](../definitions/grh_bessel_fn.md), takes values in the space of complex functions on $`\prod_{v\mid\infty}I_v`$, where $`I_v`$ is the coordinate set of the Bessel system at $`v`$. Its value at a coordinate tuple is the product of the corresponding local Bessel coordinates on side $`t`$. Group multiplication on the archimedean product and scalar multiplication on the function space are pointwise.

## Proof

Set $`Z=\iota_E(-(g\varpi)^{-1})\sigma_T(x)`$. Write $`Z_v`$ for its component at an infinite place and $`Z_f`$ for its finite part. Both primes defining $`g`$ are nonzero, and $`\varpi\ne 0`$ by [nonvanishing of the different generator](grh_varpi_ne_zero.md). Thus $`g\varpi`$ is nonzero in $`E`$.

Let $`X`$ be the entrywise finite projection of $`x`$ and $`D`$ the [Bessel lattice basis matrix](../definitions/grh_bessel_lattice_basis.md), so $`x_f`$ has matrix $`D^{-1}XD`$. The outer identity block of $`D^{-1}`$ leaves each row coordinate indexed by $`e_i`$ unchanged. The corresponding block of $`D`$ fixes each column vector $`e_i`$, and its middle block fixes the column vector $`z`$. Thus for each consecutive pair $`(e_i,s)`$ in the frame $`(e_1,\ldots,e_{\varrho},z)`$, the entry of $`D^{-1}XD`$ in row $`e_i`$ and column $`s`$ equals $`X_{e_i,s}`$. Summing these entries and commuting finite projection with the sum gives $`\sigma_{T_{\mathrm{lat}}}(x_f)=\sigma_T(x)_f`$, where $`T_{\mathrm{lat}}`$ is the middle Gram matrix in the lattice basis. Write $`\iota_f`$ for the finite component of $`\iota_E`$. By the definition of the [finite idele](../definitions/grh_g_idele.md) $`g`$, the inverse of the unit representing $`g`$ has underlying finite adele $`\iota_f(g^{-1})`$. The [self-dual character](../definitions/grh_self_dual_char.md) $`\psi_S`$ multiplies its argument by $`\iota_f(-\varpi^{-1})`$ before applying $`\psi_{E,f}`$. Combining these facts in the definition of $`\chi_S`$ gives

```math
\chi_S\bigl(x_f\bigr)
=\psi_{E,f}\bigl(\iota_f(-\varpi^{-1})\iota_f(g^{-1})\sigma_T(x)_f\bigr)
=\psi_{E,f}(Z_f).
```

This denominator has absolute value one because the [finite standard character](../library/tate_fourier_analysis/definitions/lib_standard_additive_character_adeles.md) $`\psi_{E,f}`$ takes values in the unit circle.

For an infinite place $`v`$, let $`n_v=(x_\infty)_v`$. Entrywise evaluation preserves the zero entries below the level blocks and the identity entries in the diagonal blocks. The subsequent conjugation is by an invertible diagonal matrix, so it also preserves these entries, as in preservation of block unitriangularity under block upper triangular conjugation. Thus $`n_v`$ lies in the Bessel unipotent subgroup $`\mathsf U`$ of $`G_1`$.

Write $`f_0,\ldots,f_{\varrho}`$ for the frame in order, with $`f_{\varrho}=z`$. By the [basis scales along the Bessel frame](grh_basis_scale_bessel_frame.md), the scale at $`f_a`$ is $`\kappa_v^{\varrho-a}/\sqrt{N}`$. All the scales are nonzero by [nonvanishing of the normalized basis scales](grh_basis_scale_ne_zero.md). For $`0\le a<\varrho`$, the exponents at $`f_a`$ and $`f_{a+1}`$ differ by one, so the ratio of the latter scale to the former is $`\kappa_v^{-1}`$. By the [matrix entries of the adelic-to-infinite homomorphism](grh_adelic_to_inf_apply.md), each entry contributing to $`\sigma_T(n_v)`$ is the corresponding entry of $`x`$ evaluated at $`v`$ and multiplied by this ratio. Summing and substituting the [complex expression](grh_coe_kappa.md) for $`\kappa_v`$ gives

```math
\sigma_T(n_v)=\kappa_v^{-1}\sigma_T(x)_v
=\frac{2\pi i}{\Phi_v(g\varpi)}\sigma_T(x)_v
=-2\pi i Z_v.
```

Since $`S_v`$ provides a [cut pair](../definitions/grh_is_cut_pair.md), the local Bessel map on the chosen side is a [Bessel function](../definitions/grh_is_bessel_function.md) at every place. By the unipotent equivariance in the definition of a Bessel function, the local Bessel vector at $`n_vy_v`$ is the vector at $`y_v`$ multiplied by $`\exp(\sigma_T(n_v)-\overline{\sigma_T(n_v)})`$. Since $`\sigma_T(n_v)=-2\pi i Z_v`$, the exponent is $`-2\pi i(Z_v+\overline{Z_v})=-2\pi i\,2\mathrm{Re}Z_v`$. Taking the indicated coordinate at each place and multiplying the local identities therefore multiplies every coordinate of $`W_{S,t}(y)`$ by the same scalar

```math
\exp\!\left(-2\pi i\sum_{v\mid\infty}2\mathrm{Re}Z_v\right).
```

By the definition of $`\psi_E`$, this scalar times $`\psi_{E,f}(Z_f)`$ equals $`\psi_E(Z)`$. Dividing by the nonzero finite character value identified above gives the claimed equality at every coordinate.

## Formalization

[Pinned Lean declaration](https://github.com/lsernau/grh-lean/blob/72fead102f663d5c7a407964a13dc0cf9d977207/grh-compact/src/New/Filling/LevelBridge.lean#L88-L96)

```lean
/-- For adelic x in the unipotent group 𝖴, left translation by the archimedean part of x
multiplies W(y) by ψ(−σ(x)/gϖ) divided by the finite character `Filling.unipotentChar` of the finite
part of x; σ is `simpleRootSum`. -/
lemma besselFn_adelicToInf_mul [Side] (h : x ∈ besselU) y : S.besselFn (S.adelicToInf x * y) =
    (stdAddChar E (↑(-(S.g * S.ϖ : E)⁻¹) * simpleRootSum x) / S.unipotentChar (S.adelicToFin x)) •
  S.besselFn y := by
  set z : 𝔸 E := _ * _; rw [show unipotentChar .. = ψf E z.2 by aesop]
  simp [besselFn, fun v ↦ (by simp [z, simpleRootSum, fst_sum, ← sum_mul, ↓adelicToInf_apply,
    ↓basisScale_besselFrame, pow_sub₀, pow_succ', div_eq_inv_mul, coe_kappa, field] : simpleRootSum
    (S.adelicToInf x v) = -π * 2 * .I * z.1 v), stdAddChar, wave, ↓sub_conj, ← Complex.exp_sum,
    mul_sum, sum_mul, ((besselSys ..).tail.isBesselFunction _).2 (S.adelicToInf x _)
    (conj_mem_unitriangular (blockTriangular_diagonal _) (h.map_mem_unitriangularOn _))]
```
