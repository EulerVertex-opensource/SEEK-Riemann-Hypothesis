---
type: lemma
title: "Equality of unipotent character values under Bessel conjugation modulo the principal level"
status: draft
source:
  kind: note
depends_on: [lib_finite_adele_character_annihilator_inverse_different, grh_inv_mul_simple_root_sum_mem, grh_principal_level_eq_unitary_level, grh_simple_root_sum_mul, grh_mem_unitri_group_of_mem_bessel_u, grh_mem_unitri_group_of_mem_floor_group, grh_incl_h_fin_mem_bessel_h]
uses_definitions: [grh_incl_h_fin, grh_unipotent_char, grh_self_dual_char, grh_filling_2, grh_lat_middle, grh_split_gram, grh_fi_level, grh_g_idele]
tags: [lean, lean-source-deps, grh-lean, native]
formal:
  system: lean4
  decl: "Filling.unipotentChar_eq_of_mem_principalLevel"
  module: "New.Filling.NearTerms"
  repo: "https://github.com/lsernau/grh-lean"
  rev: "72fead102f663d5c7a407964a13dc0cf9d977207"
  file: "New/Filling/NearTerms.lean"
  lines: "135-141"
  statement_hash: "10b7469c766a"
  proof_hash: "63700333b1a0"
---

## Statement

Let $`E`$ be a CM number field equipped with a choice of complex embedding inducing each infinite place. Fix a shape $`\mathfrak s`$ and a [filling datum](../definitions/grh_filling_2.md) $`S`$ for $`(E,\mathfrak s)`$. Write $`A=\mathbb A_{E,f}`$ for the finite adeles, $`T=T^{\mathrm{lat}}_{S,A}`$ for the [middle Gram matrix in the lattice basis](../definitions/grh_lat_middle.md), and $`G=U(J_T)`$ for the full unitary group over $`A`$ of the [split Gram matrix](../definitions/grh_split_gram.md) $`J_T`$. Let $`\mathcal U\subseteq G`$ be the Bessel unipotent subgroup, consisting of block upper triangular matrices with identity diagonal blocks for the [levels](../definitions/grh_fi_level.md) of the indices. Let $`K(g)`$ be the principal congruence subgroup, the kernel of reduction on the integral lattice stabilizer at the chosen places, viewed as a subgroup of $`G`$.

For the frame $`(f_1,\ldots,f_{\varrho+1})=(e_1,\ldots,e_\varrho,z)`$, put $`\sigma(x)=\sum_{i=1}^{\varrho}x_{f_i,f_{i+1}}`$. Write $`g\in A^\times`$ for the [finite idele given by the product of the two level primes](../definitions/grh_g_idele.md), and set $`\chi_S(x)=\psi_S(g^{-1}\sigma(x))`$ for $`x\in G`$, the [unipotent character](../definitions/grh_unipotent_char.md), where $`\psi_S\colon A\to\mathbb C`$ is the [self-dual additive character](../definitions/grh_self_dual_char.md) $`a\mapsto\psi_f(-a/\varpi)`$ of the filling datum, viewed as complex-valued.

Let $`u,v\in G`$ satisfy $`u,v\in\mathcal U`$. For every $`m\in U(I_\kappa)(A)`$, the unitary group of the identity form on $`A^\kappa`$, let $`h\in G`$ be the [finite adelic inclusion](../definitions/grh_incl_h_fin.md) of $`m`$: the image of $`m`$ acting on $`X_0`$ and expressed in the lattice basis. If $`u^{-1}(h^{-1}vh)\in K(g)`$, then $`\chi_S(v)=\chi_S(u)`$.

## Proof

Put $`k=u^{-1}(h^{-1}vh)`$ and let $`\widehat{\mathcal O}_E\subseteq A`$ be the subring of adeles integral at every finite place. Since [the principal level defined by reduction equals the unitary congruence subgroup](grh_principal_level_eq_unitary_level.md), $`k`$ belongs to the unitary level for $`\widehat{\mathcal O}_E`$, $`g`$, and $`J_T`$. In particular, every entry of $`g^{-1}(k-I)`$ lies in $`\widehat{\mathcal O}_E`$. Consecutive frame indices are distinct, so the corresponding entries of $`I`$ are zero. Summing those entries gives $`g^{-1}\sigma(k)\in\widehat{\mathcal O}_E`$, as in [the normalized simple-root sum lies in the level subring](grh_inv_mul_simple_root_sum_mem.md). Since [the self-dual additive character is trivial on integral finite adeles](../library/tate_fourier_analysis/assets/lib_finite_adele_character_annihilator_inverse_different.md), $`\psi_S(g^{-1}\sigma(k))=1`$.

Let $`n=\varrho+1`$ be the number of frame vectors, and let $`B=Q_n`$ be the Bessel subgroup on the full frame, the subgroup of $`G`$ unitriangular on the $`n`$ frame vectors. Since [the Bessel unipotent subgroup is contained in every](grh_mem_unitri_group_of_mem_bessel_u.md) $`Q_l`$, $`u`$ and $`v`$ lie in $`B`$. Since [the finite adelic inclusion lands in the Bessel subgroup](grh_incl_h_fin_mem_bessel_h.md), $`h`$ lies in the floor group $`H_n`$, so $`h`$ lies in $`B`$ as well because [the floor group](grh_mem_unitri_group_of_mem_floor_group.md) $`H_l`$ is contained in $`Q_l`$. Since $`B`$ is a subgroup, it contains $`h^{-1}`$, $`h^{-1}v`$, $`h^{-1}vh`$, and $`k`$. By the [additivity of the simple-root sum on the Bessel subgroup](grh_simple_root_sum_mul.md), $`\sigma`$ sends products of elements of $`B`$ to sums. Since $`\sigma(I)=0`$, applying this to $`h^{-1}h=I`$ gives $`\sigma(h^{-1})+\sigma(h)=0`$. Thus
```math
\sigma(h^{-1}vh)=\sigma(h^{-1})+\sigma(v)+\sigma(h)=\sigma(v).
```
Also $`uk=h^{-1}vh`$, so $`\sigma(v)=\sigma(uk)=\sigma(u)+\sigma(k)`$. Distributing multiplication by $`g^{-1}`$ and using that $`\psi_S`$ is an additive character yields
```math
\chi_S(v)=\psi_S\bigl(g^{-1}\sigma(u)+g^{-1}\sigma(k)\bigr)
=\psi_S(g^{-1}\sigma(u))\,\psi_S(g^{-1}\sigma(k))
=\chi_S(u).
```


## Formalization

[Pinned Lean declaration](https://github.com/lsernau/grh-lean/blob/72fead102f663d5c7a407964a13dc0cf9d977207/grh-compact/src/New/Filling/NearTerms.lean#L135-L141)

```lean
/-- If u, v ∈ 𝖴 and h ∈ H are finite adelic points with u⁻¹ h⁻¹ v h ∈ K(g), then the character
`Filling.unipotentChar` takes the same value at u and v. -/
lemma Filling.unipotentChar_eq_of_mem_principalLevel {u v} (hu : u ∈ besselU) (hv : v ∈ besselU) g
    (hk : u⁻¹ * ((S.inclHFin g)⁻¹ * v * S.inclHFin g) ∈ S.principalLevel) : S.unipotentChar v =
  S.unipotentChar u := by erw [← mul_one (S.unipotentChar u), ← S.selfDualChar_eq_one_of_mem _
  (inv_mul_simpleRootSum_mem (S.principalLevel_eq_unitaryLevel.le hk)),
  ← S.selfDualChar.map_add_eq_mul, ← mul_add, ← simpleRootSum_mul] <;> grind [unipotentChar,
  simpleRootSum_mul, mul_mem, inv_mem, mem_unitriGroup_of_mem_besselU,
  mem_unitriGroup_of_mem_floorGroup, mul_inv_cancel_left, inclHFin_mem_besselH]
```
