---
type: lemma
title: "Division by the chart scalar $z\\tau$ preserves the exponent bounds of a Galois difference"
status: draft
source:
  kind: note
depends_on: [grh_mem_with_exponents_of_smul, grh_not_frob_e_dvd_z_tau, grh_smul_sub_mem_z_tau_kisin_loc_ainf, grh_z_tau_unit_smul]
uses_definitions: [grh_kisin_loc, grh_with_exponents, grh_z_tau_unit, grh_kisin_loc_ainf, grh_kisin_ainf, grh_value_field, grh_jump_lattice_forms, grh_forms_of_type, grh_letter_part, grh_gal_monoid]
tags: [lean, lean-source-deps, grh-lean, native]
formal:
  system: lean4
  decl: "Lift.KummerChart.JumpLattice.smul_sub_mem_zTauUnit_smul_of_deep"
  module: "New.Lift.ExponentLattices"
  repo: "https://github.com/lsernau/grh-lean"
  rev: "72fead102f663d5c7a407964a13dc0cf9d977207"
  file: "New/Lift/ExponentLattices.lean"
  lines: "256-258"
  statement_hash: "82da8a35b482"
  proof_hash: "b2684ff08c23"
---

## Statement

Let $`p`$ be prime, let $`\Gamma`$ be a group equipped with a homomorphism $`j\colon\Gamma\to\mathrm{Gal}(\overline{\mathbb Q}_p/\mathbb Q_p)`$ with open image, and let $`k`$ be a Kummer chart for this group, with distinguished subgroup $`\Gamma'`$. Let $`O`$ be a coefficient datum for $`k`$ and $`L`$ a jump lattice over $`O`$. Write $`T`$ for the underlying lattice of $`L`$ and $`V=W(C^\flat)\otimes_{\mathbb Z_p}T`$ for its ambient module. Let $`i\in\mathbb F_{p^f}^{\times}`$ be a letter of $`k`$ and let $`c\colon\mathbb N\times\mathbb Z\to\mathbb Z`$ be arbitrary.

Write $`M=\mathfrak M_{\inf}^{\mathrm{loc}}(L)`$ for the [saturation](../definitions/grh_kisin_loc_ainf.md) of the [Kisin module](../definitions/grh_kisin_ainf.md) $`\mathfrak M_{\inf}(L)`$ in $`V`$ by finite products of the chart elements $`\varphi^a(E)`$ for $`a\in\mathbb N`$. Write $`\mathcal N=\mathfrak M^{\mathrm{loc}}(L)`$ for the [localized Kisin module](../definitions/grh_kisin_loc.md), the submodule of $`M`$ consisting of the points $`v`$ with $`\mu(v)\in\mathcal K_0`$ for every $`\mu\in\mathcal F_L`$; here $`\mathcal K_0`$ is the [de Rham value field](../definitions/grh_value_field.md) at index $`0`$ and $`\mathcal F_L`$ is the set of [de Rham forms](../definitions/grh_jump_lattice_forms.md) on $`L`$. Let $`Q_{i,c}=X^{c}_{i}(L)`$ be the [letter submodule with exponents](../definitions/grh_with_exponents.md) $`c`$. This is the submodule of $`M\cap V^{\zeta=[i]}`$ consisting of the vectors $`v`$ such that for every $`a\in\mathbb N`$, every $`u\in U_{i_a}`$, and every $`\mu\in\mathcal F_L(i_a,u)`$ (the [forms of type](../definitions/grh_forms_of_type.md) $`(i_a,u)`$), in that order, one has

```math
\mu(\varphi^{-a}v)\in t^{c(a,u)}B_{\mathrm{dR}}^+,
\qquad i_a=\sigma^{-a}(i),\quad \sigma(b)=b^p.
```

Here $`V^{\zeta=[i]}`$ is the [letter eigensubmodule](../definitions/grh_letter_part.md), on which the coefficient root $`\zeta`$ acts by the Teichmüller lift of $`i`$. Put $`\delta=z\tau\in A_{\inf}`$ and write $`\tau z\in W(C^\flat)^\times`$ for the [unit representing its image](../definitions/grh_z_tau_unit.md).

For every $`x\in V`$ and every $`g\in\Gamma'=\{(0,\gamma):\gamma\in\Gamma'\}\subseteq\mathbb Z\times\Gamma`$ (the [Galois submonoid](../definitions/grh_gal_monoid.md)), acting diagonally on $`V`$, if $`x\in\mathcal N`$ and $`g\cdot x-x\in Q_{i,c}`$, then

```math
(\tau z)^{-1}\cdot(g\cdot x-x)\in Q_{i,c}.
```

## Proof

Set $`y=(\tau z)^{-1}\cdot(g\cdot x-x)`$. Since $`x\in\mathcal N`$, [divisibility](grh_smul_sub_mem_z_tau_kisin_loc_ainf.md) by $`z\tau`$ of Galois differences on the localized Kisin module, applied to $`g`$ and $`x`$, gives $`y\in M`$. For every $`a\in\mathbb N`$, [no Frobenius iterate](grh_not_frob_e_dvd_z_tau.md) of $`E`$ divides $`z\tau`$, so $`\varphi^a(E)\nmid\delta`$ in $`A_{\inf}`$, with $`\varphi^a(E)`$ viewed in $`A_{\inf}`$ via the inclusion of the chart ring.

Since [the unit](grh_z_tau_unit_smul.md) $`\tau z`$ acts on $`V`$ as $`\delta`$ does, the scalar action law gives

```math
\delta\cdot y=(\tau z)\cdot y=\bigl((\tau z)(\tau z)^{-1}\bigr)\cdot(g\cdot x-x)=g\cdot x-x.
```

The second hypothesis therefore gives $`\delta\cdot y\in Q_{i,c}`$. By [saturation of the exponent submodule under scalars not divisible by any](grh_mem_with_exponents_of_smul.md) $`\varphi^a(E)`$, if $`r\in A_{\inf}`$ is divisible by none of the $`\varphi^a(E)`$, $`v\in M`$, and $`r\cdot v\in Q_{i,c}`$, then $`v\in Q_{i,c}`$. Applying it with $`r=\delta`$ and $`v=y`$ gives the claimed membership.

## Formalization

[Pinned Lean declaration](https://github.com/lsernau/grh-lean/blob/72fead102f663d5c7a407964a13dc0cf9d977207/grh-compact/src/New/Lift/ExponentLattices.lean#L256-L258)

```lean
/-- If x lies in 𝒩, g in Γ', and gx − x has exponents c at the letter i, then (gx − x)/(zτ) also
has exponents c at i. -/
lemma smul_sub_mem_zTauUnit_smul_of_deep (hx : x ∈ L.kisinLoc) (H : g • x - x ∈ withExponents i c) :
    k.zTauUnit⁻¹ • (g • x - x) ∈ withExponents i c := mem_withExponents_of_smul not_frobE_dvd_zTau
  (smul_sub_mem_zTau_kisinLocAinf g hx) (by simpa [← zTauUnit_smul])
```
