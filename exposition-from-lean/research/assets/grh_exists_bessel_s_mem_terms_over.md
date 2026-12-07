---
type: lemma
title: "Rational Bessel terms over the reduced Bessel subgroup"
status: draft
source:
  kind: note
depends_on: [grh_range_incl_h_fin, grh_mem_bessel_s, grh_mem_unitri_group_of_mem_floor_group, grh_incl_h_fin_mem_bessel_h, grh_exists_bessel_u_approx, grh_to_bessel_h_mem, grh_rat_to_fin_to_bessel_h]
uses_definitions: [grh_filling_is_admissible, grh_reduced_image, grh_terms_over, grh_incl_h_fin, grh_to_bessel_h, grh_rat_to_fin, grh_filling_classes, grh_bessel_u]
tags: [lean, lean-source-deps, grh-lean, native]
formal:
  system: lean4
  decl: "Filling.exists_besselS_mem_termsOver"
  module: "New.Filling.NearTerms"
  repo: "https://github.com/lsernau/grh-lean"
  rev: "72fead102f663d5c7a407964a13dc0cf9d977207"
  file: "New/Filling/NearTerms.lean"
  lines: "158-165"
  statement_hash: "ecdb06987272"
  proof_hash: "f5d234bb2165"
---

## Statement

Let $`E`$ be a CM number field with a chosen complex embedding inducing each infinite place. Let $`\mathfrak s=(\varrho,\kappa,k_0)`$ be a shape, with $`\varrho\in\mathbb N`$, $`\kappa`$ a finite index set, and $`k_0\in\kappa`$. Let $`S`$ be a filling datum of shape $`\mathfrak s`$ over $`E`$ such that $`S`$ [is admissible](../definitions/grh_filling_is_admissible.md).

Write $`G_S(E)`$ for the unitary group over $`E`$ in the standard basis, with $`\varrho`$ hyperbolic planes and middle Gram matrix $`\mathrm{diag}(I_\kappa,-N)`$, where $`N`$ is the prime of $`S`$. Write $`G^{\mathrm{lat}}_f`$ for the corresponding unitary group over the finite adeles $`\mathbb A_{E,f}`$ in the lattice basis of $`S`$. Let $`\mathsf S_E\le G_S(E)`$ and $`\mathsf S_f\le G^{\mathrm{lat}}_f`$ be the respective Bessel subgroups, given by the subgroup $`Q_{\varrho+1}`$ unitriangular on the first $`\varrho+1`$ frame vectors. Write $`\gamma\mapsto\gamma_f`$ for the [finite adelic image](../definitions/grh_rat_to_fin.md) $`G_S(E)\to G^{\mathrm{lat}}_f`$ expressed in the lattice basis. Let $`K^{\mathrm{lat}}\le G^{\mathrm{lat}}_f`$ be the lattice stabilizer, and let $`\mathrm{red}\colon K^{\mathrm{lat}}\to \mathsf G_S`$ be the reduction at the chosen places, where

```math
\mathsf G_S=\prod_{i\in\{0,1\}}\prod_{w\in \mathcal P_i}\mathrm{GL}_{I_{\mathrm{Bessel}}}(k_w),
\qquad I_{\mathrm{Bessel}}=\{0,\ldots,\varrho-1\}\sqcup\kappa\sqcup\{z\}\sqcup\{0,\ldots,\varrho-1\}.
```

Here $`\mathcal P_i`$ is the set of chosen places of $`S`$ over the $`i`$-th level prime, $`k_w`$ is the residue field at $`w`$, and reduction is entrywise at the chosen places.

Let $`H_E^0`$ and $`H_f^0`$ be the unitary matrix groups of the identity form on $`\kappa`$ over $`E`$ and $`\mathbb A_{E,f}`$ respectively. Write $`\eta\mapsto\eta_f`$ for the finite adelic embedding $`H_E^0\to H_f^0`$, $`K_c`$ for the column level of $`S`$, and $`\mathcal C_S=\Gamma_f\backslash H_f^0/K_c`$, with $`\Gamma_f`$ the image of $`H_E^0`$, for the [class set](../definitions/grh_filling_classes.md). For $`a\in\mathcal C_S`$, let $`\tilde a`$ be its chosen representative and let $`h_a=h_{\tilde a}`$ be its image under the [finite adelic inclusion](../definitions/grh_incl_h_fin.md) $`y\mapsto h_y`$ of $`H_f^0`$ into $`G^{\mathrm{lat}}_f`$.

For every $`c\in\mathcal C_S`$ and every $`\sigma\in \mathsf G_S`$, if $`\sigma\in\mathrm{red}(\mathsf S_f\cap K^{\mathrm{lat}})`$, then there exist $`d\in\mathcal C_S`$ and $`\gamma\in \mathsf S_E`$ such that $`h_c^{-1}\gamma_fh_d`$ belongs to $`K^{\mathrm{lat}}`$ and has reduction $`\sigma`$.

## Proof

Let $`K(g)`$ be the principal congruence subgroup, the kernel of $`\mathrm{red}`$ viewed as a subgroup of $`G^{\mathrm{lat}}_f`$. Admissibility requires that $`K_c`$ be the preimage of $`K(g)`$ under $`y\mapsto h_y`$. Fix $`c`$ and $`\sigma`$ as in the statement and choose $`k\in K^{\mathrm{lat}}\cap \mathsf S_f`$ with $`\mathrm{red}(k)=\sigma`$.

By [the fact that the finite adelic inclusion lands in the Bessel subgroup](grh_incl_h_fin_mem_bessel_h.md), $`h_c`$ belongs to the finite adelic Bessel middle subgroup $`\mathsf H_f`$. [The inclusion of the floor group in the unitriangular group](grh_mem_unitri_group_of_mem_floor_group.md) puts it in $`\mathsf S_f`$, so $`h_ck\in \mathsf S_f`$. By [the decomposition](grh_mem_bessel_s.md) $`\mathsf S=\mathsf U\mathsf H`$ and [the identification of the image of the finite adelic inclusion](grh_range_incl_h_fin.md), write

```math
h_ck=u\,h_y
```

with $`u`$ in the lattice-basis finite adelic [Bessel unipotent subgroup](../definitions/grh_bessel_u.md) $`\mathsf U_f`$ and $`y\in H_f^0`$. The factorization lemma applies because the finite adeles have trace-one element $`1/2`$ and the split lattice Gram matrix is Hermitian and invertible.

Apply [strong approximation for the Bessel unipotent subgroup modulo a conjugated principal level](grh_exists_bessel_u_approx.md) to $`u`$ with conjugating element $`h_y`$. It gives $`x`$ in the standard-basis Bessel unipotent subgroup $`\mathsf U_E`$ over $`E`$ such that

```math
p=h_y^{-1}u^{-1}x_fh_y\in K(g).
```

Let $`d`$ be the double coset of $`y`$. Since $`\tilde d`$ represents that same coset, the factorization through a chosen double coset representative gives $`\eta\in H_E^0`$ and $`t\in K_c`$ with $`y=\eta_f\tilde dt`$. Set $`\gamma=x\,\iota_{\mathfrak s,N}(\eta)`$, using the standard-basis [block-diagonal embedding](../definitions/grh_to_bessel_h.md) over $`E`$ at the parameter $`N`$. By [the inclusion of the image of the middle unitary group in the Bessel subgroup](grh_to_bessel_h_mem.md) the second factor lies in the rational Bessel middle subgroup $`\mathsf H_E`$, so [the decomposition](grh_mem_bessel_s.md) $`\mathsf S=\mathsf U\mathsf H`$ gives $`\gamma\in \mathsf S_E`$.

[The compatibility of the Bessel embedding with passage to finite adeles](grh_rat_to_fin_to_bessel_h.md) identifies $`\iota_{\mathfrak s,N}(\eta)_f`$ with $`h_{\eta_f}`$. The double-coset factorization therefore gives $`\gamma_fh_d=x_fh_yh_t^{-1}`$. Using $`h_ck=uh_y`$, we obtain

```math
h_c^{-1}\gamma_fh_d
=k\,h_y^{-1}u^{-1}x_fh_yh_t^{-1}
=k\,p\,h_t^{-1}.
```

Since $`t\in K_c`$, we have $`h_t\in K(g)`$. Thus $`ph_t^{-1}\in K(g)\le K^{\mathrm{lat}}`$ and its reduction is the identity. The displayed product lies in $`K^{\mathrm{lat}}`$ and reduces to $`\mathrm{red}(k)=\sigma`$. This is precisely the condition $`\gamma\in \mathcal T(c,\sigma,d)`$ that $`\gamma`$ is a [term over](../definitions/grh_terms_over.md) $`(c,\sigma,d)`$.

## Formalization

[Pinned Lean declaration](https://github.com/lsernau/grh-lean/blob/72fead102f663d5c7a407964a13dc0cf9d977207/grh-compact/src/New/Filling/NearTerms.lean#L158-L165)

```lean
lemma Filling.exists_besselS_mem_termsOver [ok : S.IsAdmissible] c {σ} :
    σ ∈ S.reducedImage besselS → ∃ d, ∃ γ ∈ besselS, γ ∈ S.termsOver c σ d := fun ⟨k, hk, _⟩ ↦ by
  obtain ⟨u, hu, _, ⟨g, ⟨⟩⟩, e⟩ := S.range_inclHFin ▸ mem_besselS.1
    (mul_mem (mem_unitriGroup_of_mem_floorGroup (inclHFin_mem_besselH c.out)) hk)
  obtain ⟨⟨x, hx, l⟩, d, η, a, rfl⟩ := exists_besselU_approx hu (S.inclHFin g),
    exists_eq_map_mul_rep_mul stdEmbFin S.columnLevel (·.out_eq) g
  exact ⟨d, x * toBesselH _ _ η, mem_besselS.2 ⟨_, hx, _, toBesselH_mem η, rfl⟩, (div_mem l (ok.1.le
    a.2)).imp' (k * ·) (by simp_all [division_def, ← mul_inv_eq_of_eq_mul e, ratToFin_toBesselH η])⟩
```
