---
type: lemma
title: "Rational approximation preserving the unipotent character"
status: draft
source:
  kind: note
depends_on: [grh_exists_bessel_u_approx, grh_bessel_s_le_normalizer_bessel_u, grh_mem_unitri_group_of_mem_floor_group, grh_incl_h_fin_mem_bessel_h, grh_unipotent_char_eq_of_mem_principal_level, grh_mem_bessel_u, grh_to_lat_basis_mem_bessel_u]
uses_definitions: [grh_term_position, grh_unipotent_char, grh_rat_to_fin, grh_filling_h, grh_fi_level, grh_filling_classes, grh_incl_h_fin]
tags: [lean, lean-source-deps, grh-lean, native]
formal:
  system: lean4
  decl: "Filling.exists_rat_approx_unipotentChar_eq"
  module: "New.Filling.NearTerms"
  repo: "https://github.com/lsernau/grh-lean"
  rev: "72fead102f663d5c7a407964a13dc0cf9d977207"
  file: "New/Filling/NearTerms.lean"
  lines: "152-156"
  statement_hash: "421de054b293"
  proof_hash: "959a1e6a2d6f"
---

## Statement

Let $`E`$ be a CM number field equipped with a CM type, let $`\mathfrak s=(\rho,\kappa,k_0)`$ be a shape, and let $`S`$ be a filling of shape $`\mathfrak s`$ over $`E`$. Here $`\rho`$ counts the hyperbolic pairs, $`\kappa`$ is a finite index set for the standard hermitian summand $`X_0`$, and $`k_0\in\kappa`$. Write $`G_S(E)`$ for the rational unitary group in the standard basis and $`G^{\mathrm{lat}}_f`$ for the finite adelic unitary group in the lattice basis. Their common form has $`\rho`$ hyperbolic pairs and middle summand $`X_0\oplus Ez`$, whose standard Gram matrix is $`\mathrm{diag}(I_\kappa,-N)`$ for the prime $`N`$ of $`S`$. Let $`\mathsf U(E)\subseteq G_S(E)`$ and $`\mathsf U_f\subseteq G^{\mathrm{lat}}_f`$ be the respective Bessel unipotent subgroups, consisting of block upper triangular elements with identity diagonal blocks for the [levels](../definitions/grh_fi_level.md) $`\mathrm{lev}`$.

Write $`\gamma\mapsto\gamma_f`$ for the [map](../definitions/grh_rat_to_fin.md) $`G_S(E)\to G^{\mathrm{lat}}_f`$ taking rational points to their finite adelic images in the lattice basis. Let $`K(g)\subseteq G^{\mathrm{lat}}_f`$ be the principal congruence subgroup, the kernel of reduction of the integral lattice stabilizer at the chosen finite places of $`S`$. Write $`\chi_S\colon G^{\mathrm{lat}}_f\to\mathbb C`$ for the [unipotent character](../definitions/grh_unipotent_char.md). It is given by $`\chi_S(v)=\psi_f(-\sigma(v)/(g\varpi))`$, where $`g`$ is the product of the two level primes, $`\varpi`$ is the specified generator of the different, and $`\sigma(v)`$ sums the entries immediately above the diagonal in the $`(e_1,\ldots,e_\rho,z)`$ frame block.

For every $`c\in \mathcal C_S=\Gamma_f\backslash H_f/K_c`$, the set of [classes](../definitions/grh_filling_classes.md), let $`h_c`$ be the [image](../definitions/grh_incl_h_fin.md) in $`G^{\mathrm{lat}}_f`$ of $`\tilde c`$, where $`H_f`$ is the finite adelic unitary group of the standard form on $`X_0`$, $`\Gamma_f`$ is the image of its rational points, $`K_c`$ is the column level of $`S`$, and $`\tilde c\in H_f`$ is the representative selected by the construction. For every $`u\in \mathsf U_f`$ there exists $`u_0\in \mathsf U(E)`$ such that
```math
u^{-1}\bigl(h_c^{-1}(u_0)_fh_c\bigr)\in K(g)
\qquad\text{and}\qquad
\chi_S((u_0)_f)=\chi_S(u).
```

## Proof

Fix $`c`$ and $`u\in \mathsf U_f`$, and set $`h=h_c`$. By [the fact that the finite adelic inclusion lands in the Bessel subgroup](grh_incl_h_fin_mem_bessel_h.md), $`h`$ lies in the finite adelic Bessel middle subgroup $`\mathsf H=H_{\rho+1}`$. By [the inclusion of the floor group in the unitriangular group](grh_mem_unitri_group_of_mem_floor_group.md), it therefore lies in $`Q_{\rho+1}=\mathsf S`$. [The normalization of the Bessel unipotent subgroup by the Bessel subgroup](grh_bessel_s_le_normalizer_bessel_u.md) implies that $`h`$ normalizes $`\mathsf U_f`$. Thus $`x=huh^{-1}`$ belongs to $`\mathsf U_f`$.

Apply [strong approximation for the Bessel unipotent subgroup modulo a conjugated principal level](grh_exists_bessel_u_approx.md) to $`x`$ with the conjugating element $`y=h`$. This gives $`u_0\in \mathsf U(E)`$ satisfying
```math
h^{-1}\bigl(x^{-1}(u_0)_f\bigr)h\in K(g).
```
Since $`x^{-1}=hu^{-1}h^{-1}`$, associativity and cancellation give
```math
h^{-1}\bigl(x^{-1}(u_0)_f\bigr)h
=u^{-1}\bigl(h^{-1}(u_0)_fh\bigr).
```
The expression in parentheses on the right is the [term position](../definitions/grh_term_position.md) $`\mathrm{pos}_S(c,c,u_0)`$, so this proves the required congruence.

Let $`w`$ be the entrywise image of $`u_0`$ in the finite adelic unitary group in the standard basis. By the [entrywise criterion for Bessel unipotence](grh_mem_bessel_u.md), the blocks of $`u_0`$ below the level diagonal are zero and its diagonal blocks are identities. The embedding of $`E`$ into its finite adeles preserves $`0`$ and $`1`$, so $`w`$ satisfies the same criterion. The lattice basis matrix $`B`$ changes only the middle level, so $`B`$ and $`B^{-1}`$ are block diagonal by level. By [preservation of Bessel unipotence under change to the lattice basis](grh_to_lat_basis_mem_bessel_u.md), applied to $`w`$, we obtain $`v=(u_0)_f=B^{-1}wB\in\mathsf U_f`$. We now have $`u,v\in \mathsf U_f`$ and $`u^{-1}(h^{-1}vh)\in K(g)`$, with $`h`$ the image of $`\tilde c`$. Applying [the equality of unipotent character values under Bessel conjugation modulo the principal level](grh_unipotent_char_eq_of_mem_principal_level.md) to $`u`$, $`v`$, and $`\tilde c`$ gives $`\chi_S(v)=\chi_S(u)`$. Substituting $`v=(u_0)_f`$ shows that the same witness satisfies both conclusions.

## Formalization

[Pinned Lean declaration](https://github.com/lsernau/grh-lean/blob/72fead102f663d5c7a407964a13dc0cf9d977207/grh-compact/src/New/Filling/NearTerms.lean#L152-L156)

```lean
lemma Filling.exists_rat_approx_unipotentChar_eq c {u} (hu : u ∈ besselU) :
    ∃ u₀ ∈ besselU, u⁻¹ * S.termPosition c c u₀ ∈ S.principalLevel ∧
  S.unipotentChar (S.ratToFin u₀) = S.unipotentChar u := (exists_besselU_approx
  ((besselS_le_normalizer_besselU (mem_unitriGroup_of_mem_floorGroup (inclHFin_mem_besselH c.out))
  _).1 hu) (S.h c)).imp (by simp_all [unipotentChar_eq_of_mem_principalLevel hu _ c.out])
```
