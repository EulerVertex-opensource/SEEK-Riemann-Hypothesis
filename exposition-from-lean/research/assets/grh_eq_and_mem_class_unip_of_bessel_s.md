---
type: lemma
title: "A principal-level Bessel term forces equality of the classes and unipotent membership"
status: draft
source:
  kind: note
depends_on: [grh_exists_bessel_u_mul_to_bessel_h, grh_principal_level_eq_unitary_level, grh_mem_unitary_level_of_bessel_u_mul, grh_incl_h_fin_mem_bessel_h, grh_rat_to_fin_to_bessel_h, grh_to_lat_basis_mem_bessel_u, grh_mem_unitri_group_of_mem_floor_group, grh_bessel_s_le_normalizer_bessel_u]
uses_definitions: [grh_filling_is_admissible, grh_term_position, grh_class_unip, grh_fi_level, grh_incl_h_fin, grh_rat_to_fin, grh_to_bessel_h, grh_g_idele]
tags: [lean, lean-source-deps, grh-lean, native]
formal:
  system: lean4
  decl: "Filling.eq_and_mem_classUnip_of_besselS"
  module: "New.Filling.NearTerms"
  repo: "https://github.com/lsernau/grh-lean"
  rev: "72fead102f663d5c7a407964a13dc0cf9d977207"
  file: "New/Filling/NearTerms.lean"
  lines: "145-150"
  statement_hash: "ed8f62cbdf41"
  proof_hash: "32e2a566742a"
---

## Statement

Let $`E`$ be a CM number field equipped with a chosen complex embedding inducing each infinite place. Let $`\mathfrak s=(\rho,\kappa,k_0)`$ be a shape, with $`\rho\in\mathbb N`$, $`\kappa`$ a finite index set, and $`k_0\in\kappa`$. Let $`S`$ be a filling over $`E`$ of shape $`\mathfrak s`$ such that $`S`$ [is admissible](../definitions/grh_filling_is_admissible.md).

Write $`G_S(E)`$ for the unitary group over $`E`$ of the form with $`\rho`$ hyperbolic pairs and middle Gram matrix $`\mathrm{diag}(I_\kappa,-N)`$, where $`N`$ is the prime in $`S`$. Let $`\mathsf S(E)`$ be its Bessel subgroup, consisting of the elements unitriangular on the frame $`(e_1,\ldots,e_\rho,z)`$. Let $`\mathsf U(E)`$ be its Bessel unipotent subgroup, consisting of the block upper triangular elements with identity diagonal blocks for the [basis levels](../definitions/grh_fi_level.md) $`\mathrm{lev}`$.

Let $`U_0(R)`$ be the unitary group of $`I_\kappa`$ over $`R`$, for $`R=E,\mathbb A_{E,f}`$. Write $`\eta\mapsto\eta_f`$ for the standard finite adelic embedding $`U_0(E)\to U_0(\mathbb A_{E,f})`$ and $`K_c`$ for the column level of $`S`$. The class set is $`\Gamma_f\backslash U_0(\mathbb A_{E,f})/K_c`$, where $`\Gamma_f`$ is the image of $`U_0(E)`$. For a class $`c`$, let $`r_c`$ be its chosen representative and let $`h_c=h_{r_c}`$ be its image under the [inclusion](../definitions/grh_incl_h_fin.md) $`x\mapsto h_x`$ of $`U_0(\mathbb A_{E,f})`$ into the finite adelic unitary group $`G^{\mathrm{lat}}_f`$ in the lattice basis. Write $`\gamma\mapsto\gamma_f`$ for the [rational-to-finite-adelic map](../definitions/grh_rat_to_fin.md) into that same group and $`K(g)`$ for the principal congruence subgroup, the kernel of the filling's reduction map, viewed as a subgroup there. Set

```math
\mathsf U_c(g)=\{u\in\mathsf U(E):h_c^{-1}u_fh_c\in K(g)\}.
```

For every pair of classes $`c,d`$ and every $`\gamma\in G_S(E)`$, if $`\gamma\in\mathsf S(E)`$ and $`h_c^{-1}\gamma_fh_d\in K(g)`$, then $`c=d`$ and $`\gamma\in\mathsf U_c(g)`$.

## Proof

Since $`E`$ has characteristic zero, the image of the prime $`N`$ is a unit in $`E`$, and $`1/2`$ plus its conjugate is $`1`$. The rational split Gram matrix is Hermitian and invertible. Thus [the factorization through the middle unitary-group embedding](grh_exists_bessel_u_mul_to_bessel_h.md) applies to $`\gamma`$ and gives $`u\in\mathsf U(E)`$ and $`\eta\in U_0(E)`$ with $`\gamma=u\,\iota_{\mathfrak s,N}(\eta)`$, where the [block-diagonal embedding](../definitions/grh_to_bessel_h.md) $`\iota_{\mathfrak s,N}`$ acts on the $`I_\kappa`$ summand and fixes the other basis vectors. By [the compatibility of the Bessel embedding with passage to finite adeles](grh_rat_to_fin_to_bessel_h.md), the finite adelic image of $`\iota_{\mathfrak s,N}(\eta)`$ is $`h_{\eta_f}`$. Using the homomorphism properties of $`\gamma\mapsto\gamma_f`$ and $`x\mapsto h_x`$ and inserting $`h_ch_c^{-1}`$ gives

```math
h_c^{-1}\gamma_fh_d
 = \bigl(h_c^{-1}u_fh_c\bigr)\,h_{r_c^{-1}\eta_fr_d}.
```

Since $`u\in\mathsf U(E)`$, applying the finite adelic embedding entrywise preserves its zero blocks below the level diagonal and its identity blocks on the diagonal. The lattice basis change acts only within the middle level, so [preservation of Bessel unipotent membership under change to the lattice basis](grh_to_lat_basis_mem_bessel_u.md) gives $`u_f\in\mathsf U_{\mathrm{lat}}`$, the finite adelic Bessel unipotent subgroup in that basis. The [finite adelic inclusion](grh_incl_h_fin_mem_bessel_h.md) sends $`r_c`$ to $`h_c\in\mathsf H`$, so $`h_c^{-1}\in\mathsf H`$ as well. At $`n=\rho+1`$, the [floor group inclusion](grh_mem_unitri_group_of_mem_floor_group.md) puts $`h_c^{-1}`$ in the finite adelic Bessel subgroup $`\mathsf S`$, since the floor group at $`n`$ is $`\mathsf H`$ and the corresponding unitriangular group is $`\mathsf S`$. As $`\mathsf S`$ [normalizes](grh_bessel_s_le_normalizer_bessel_u.md) $`\mathsf U_{\mathrm{lat}}`$, the first factor $`h_c^{-1}u_fh_c`$ belongs to $`\mathsf U_{\mathrm{lat}}`$. The second belongs to the finite adelic Bessel middle subgroup $`\mathsf H`$ by [the fact that the finite adelic inclusion lands in the Bessel subgroup](grh_incl_h_fin_mem_bessel_h.md). By [the identification of the principal level with the unitary congruence subgroup](grh_principal_level_eq_unitary_level.md), $`K(g)`$ is the unitary congruence subgroup for the ring of integral finite adeles and the modulus $`g`$, the [level element viewed as a finite idele](../definitions/grh_g_idele.md), in that basis. Since the product lies in this subgroup, [the descent of unitary level membership to the Bessel middle factor](grh_mem_unitary_level_of_bessel_u_mul.md) places its second factor in $`K(g)`$. Admissibility requires that the column level be the preimage of $`K(g)`$ under $`x\mapsto h_x`$. Hence

```math
r_c^{-1}\eta_fr_d\in K_c.
```

Writing the left side as $`k\in K_c`$, we have $`r_c=\eta_fr_dk^{-1}`$. The chosen representatives therefore lie in the same double coset, so $`c=d`$. With $`r_c=r_d`$, the level membership shows that $`\eta_f`$ belongs to $`\Gamma_f\cap r_dK_cr_d^{-1}`$. This intersection is trivial by the defining property of the column level in the filling data. Thus $`\eta_f=1`$, and injectivity of the standard finite adelic embedding yields $`\eta=1`$. These are the double coset and stabilizer steps of the uniqueness of a double coset representative and its translating element.

It follows that $`\gamma=u\in\mathsf U(E)`$. Substituting $`d=c`$ into the original level hypothesis gives $`h_c^{-1}\gamma_fh_c\in K(g)`$. Together these are exactly the two conditions defining $`\mathsf U_c(g)`$.

## Formalization

[Pinned Lean declaration](https://github.com/lsernau/grh-lean/blob/72fead102f663d5c7a407964a13dc0cf9d977207/grh-compact/src/New/Filling/NearTerms.lean#L145-L150)

```lean
/-- Under the standing hypotheses, a rational element γ of the Bessel subgroup S that is a term
over (c, 1, c') forces c = c' and lies in 𝖴_c(g). -/
lemma Filling.eq_and_mem_classUnip_of_besselS [ok : S.IsAdmissible] {c d γ} (h : γ ∈ besselS) (o :
  S.termPosition c d γ ∈ S.principalLevel) : c = d ∧ γ ∈ S.classUnip c :=
  have ⟨_, u, η, _⟩ := exists_besselU_mul_toBesselH h; fun _ : c = d ∧ η = 1 ↦ by simp_all
    [classUnip] (eq_and_eq_one_of_doubleCoset_rep (·.out_eq) ((map_eq_one_iff _ Fact.out).1 <|
    (aut_columnLevel ..).le ⟨⟨·, rfl⟩, ·⟩) η (by simp_all [ok.1, principalLevel_eq_unitaryLevel,
    ↓mem_unitaryLevel_of_besselU_mul (u.termPosition_mem_besselU c) (inclHFin_mem_besselH _)]))
```
