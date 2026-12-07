---
type: lemma
title: "The finite frame change carries the standard principal level onto the principal level of the filling"
status: draft
source:
  kind: note
depends_on: [grh_mem_level_of, grh_gram_x_fin, grh_gram_bessel_lattice_basis]
uses_definitions: [grh_cm_type_2, grh_bessel_index, grh_frame_2, grh_filling_2, grh_space_2, grh_grading_2, grh_type_kernel, grh_lat_basis, lib_unitary_group_hermitian_adelic, grh_filling_g_fin, grh_incl_h_fin, grh_g_res, grh_level_of_2, grh_to_lat_basis, grh_to_bessel_h, grh_int_gl_2, grh_bessel_index_equiv]
tags: [lean, filled-from-lean]
formal:
  system: lean4
  decl: "Filling.Fits.mem_stdPrincipalLevel_iff"
  module: "New.Filling.PoincareSeries"
  repo: "https://github.com/lsernau/grh-lean"
  rev: "72fead102f663d5c7a407964a13dc0cf9d977207"
  file: "New/Filling/PoincareSeries.lean"
  lines: "91-92"
---

## Statement

**Setting.** Let $`E`$ be a [CM field with a chosen CM type](../definitions/grh_cm_type_2.md), let $`\mathfrak s=(\varrho,\kappa,k_0)`$ be a shape with [Bessel index set](../definitions/grh_bessel_index.md) $`I_{\mathrm{Bessel}}`$, let $`\varepsilon\colon I_{\mathrm{Bessel}}\to\mathbb Z^\times`$ be a sign function with a [unitary sign frame](../definitions/grh_frame_2.md) $`p`$, and let $`S`$ be a [filling datum](../definitions/grh_filling_2.md) for $`E`$ and $`\mathfrak s`$. Let $`V=(J,x)`$ be a [Hermitian space with a chosen adelic point](../definitions/grh_space_2.md) for $`(E,I_{\mathrm{Bessel}},\varepsilon)`$, let $`Y`$ be a [grading](../definitions/grh_grading_2.md) of $`V`$ with parameters $`(N,\kappa,2\varrho+1)`$, where $`N`$ is the prime of $`S`$ viewed in $`E`$, let $`l,k_w`$ be families indexed by the infinite places, and let $`\eta\in G_f(E,\kappa)`$. Assume that $`V`$ fits $`S`$ with these data: the Bessel system of $`S`$ at each infinite place $`v`$ has type $`(l_v,k_{w,v})`$, the [type kernel](../definitions/grh_type_kernel.md) $`e_{l,\varepsilon}`$ is an idempotent kernel, the grading bijection of $`Y`$ is the [standard Bessel indexing](../definitions/grh_bessel_index_equiv.md), $`\eta`$ is central in $`G_f(E,\kappa)`$, and the finite part of $`x`$ is $`x_f=u\,\eta^{\sharp}\,B^{\mathrm{lat}}\,k_1`$, where $`u`$ is a finite idele, $`\eta^\sharp`$ is the image of $`\eta`$ in the finite adelic unitary group of the filling form (standard basis), $`B^{\mathrm{lat}}`$ is the [lattice basis](../definitions/grh_lat_basis.md) of $`S`$, and $`k_1`$ belongs to the [integral general linear group](../definitions/grh_int_gl_2.md) $`\mathrm{GL}_{I_{\mathrm{Bessel}}}(\widehat{\mathcal O}_E)`$ over the ring of everywhere-integral finite adeles of $`E`$ and reduces to the identity at every chosen place of $`S`$.

**Notation.**
- $`G_f=G_f(E,I_{\mathrm{Bessel}})`$ is the [finite adelic unitary group](../library/platonov_algebraic_groups/definitions/lib_unitary_group_hermitian_adelic.md) and $`K_0\le G_f`$ its integral subgroup. Let $`\mathrm{red}^{\mathrm{std}}\colon K_0\to\mathsf G_S`$ be the family of reductions at the chosen places of $`S`$, with values in the [residue group](../definitions/grh_g_res.md), and let $`K^{\mathrm{std}}=\ker(\mathrm{red}^{\mathrm{std}})\le G_f`$ be the [level](../definitions/grh_level_of_2.md) at the chosen places with trivial residual group (the standard principal level).
- $`G^{\mathrm{lat}}_f`$ is the [finite adelic unitary group in lattice coordinates](../definitions/grh_filling_g_fin.md), $`\iota\colon G_f(E,\kappa)\to G^{\mathrm{lat}}_f`$ the [inclusion in lattice coordinates](../definitions/grh_incl_h_fin.md), and $`\mathfrak f\colon G_f\to G^{\mathrm{lat}}_f`$ the group isomorphism $`\mathfrak f(k)=\iota(\eta)^{-1}\,(B^{\mathrm{lat}})^{-1}x_f\,k\,x_f^{-1}B^{\mathrm{lat}}\,\iota(\eta)`$.
- $`K^{\mathrm{lat}}\le G^{\mathrm{lat}}_f`$ is the lattice stabilizer, $`\mathrm{red}\colon K^{\mathrm{lat}}\to\mathsf G_S`$ the reduction at the chosen places, and $`K(g)=\ker(\mathrm{red})`$, viewed as a subgroup of $`G^{\mathrm{lat}}_f`$ (the principal level of $`S`$).

**Claim.** For every $`k\in G_f`$,

```math
k\in K^{\mathrm{std}}\iff\mathfrak f(k)\in K(g).
```

## Proof

Write $`A=\mathbb A_{E,f}`$ and $`\widehat{\mathcal O}=\widehat{\mathcal O}_E\subset A`$. Both $`G_f`$ and $`G^{\mathrm{lat}}_f`$ are subgroups of $`\mathrm{GL}_I(A)`$ for $`I=I_{\mathrm{Bessel}}`$. Let $`\mathrm{GL}_I(\widehat{\mathcal O})\le\mathrm{GL}_I(A)`$ be the subgroup of integral matrices with integral inverse. The [integral subgroup](../library/platonov_algebraic_groups/definitions/lib_unitary_group_hermitian_adelic.md) is $`K_0=G_f\cap\mathrm{GL}_I(\widehat{\mathcal O})`$, and the lattice stabilizer is $`K^{\mathrm{lat}}=G^{\mathrm{lat}}_f\cap\mathrm{GL}_I(\widehat{\mathcal O})`$. The fit supplies $`k_1\in\mathrm{GL}_I(\widehat{\mathcal O})`$, so both $`k_1`$ and $`k_1^{-1}`$ have integral entries at every finite place. The fit also gives identity reduction at each chosen place. Index the chosen places of $`S`$ by the pairs $`(i,w)`$, where $`i\in\{0,1\}`$ and $`w`$ is a chosen place above the level prime $`g_i`$ of $`S`$. For each such pair, let $`\mathrm{red}_w\colon\mathrm{GL}_I(\widehat{\mathcal O})\to\mathrm{GL}_I(k_w)`$ reduce every entry along the ring homomorphism $`\widehat{\mathcal O}\to k_w`$. A ring homomorphism induces a group homomorphism on invertible matrices, so $`\mathrm{red}_w`$ is a group homomorphism. Both $`\mathrm{red}^{\mathrm{std}}`$ on $`K_0`$ and $`\mathrm{red}`$ on $`K^{\mathrm{lat}}`$ are the families $`(\mathrm{red}_w)_{(i,w)}`$ restricted to these subgroups, with values in the [residue group](../definitions/grh_g_res.md) $`\mathsf G_S=\prod_{(i,w)}\mathrm{GL}_I(k_w)`$.

**Claim 1.** For every $`k\in G_f`$, $`\mathfrak f(k)=k_1\,k\,k_1^{-1}`$ as matrices.

*Proof.* The image $`\eta^\sharp`$ of $`\eta`$ in the standard basis is the [block-diagonal embedding](../definitions/grh_to_bessel_h.md) $`\eta^\sharp=\mathrm{diag}(I_\varrho,\eta,1,I_\varrho)`$. The [inclusion in lattice coordinates](../definitions/grh_incl_h_fin.md) is this embedding followed by the [change to lattice coordinates](../definitions/grh_to_lat_basis.md), so $`\iota(\eta)=(B^{\mathrm{lat}})^{-1}\eta^\sharp B^{\mathrm{lat}}`$. Hence $`B^{\mathrm{lat}}\iota(\eta)=\eta^\sharp B^{\mathrm{lat}}`$ and $`\iota(\eta)^{-1}(B^{\mathrm{lat}})^{-1}=(\eta^\sharp B^{\mathrm{lat}})^{-1}`$. The fit gives $`x_f=u\,\eta^\sharp B^{\mathrm{lat}}k_1`$, where $`u\in A^\times`$ acts as the scalar matrix $`u\cdot1_I`$, which is central in $`\mathrm{GL}_I(A)`$. Therefore

```math
(\eta^\sharp B^{\mathrm{lat}})^{-1}x_f=u\,k_1,\qquad x_f^{-1}\,\eta^\sharp B^{\mathrm{lat}}=k_1^{-1}u^{-1},
```

and

```math
\mathfrak f(k)=(\eta^\sharp B^{\mathrm{lat}})^{-1}x_f\,k\,x_f^{-1}\eta^\sharp B^{\mathrm{lat}}=u\,k_1kk_1^{-1}\,u^{-1}=k_1kk_1^{-1},
```

where the last equality holds because $`u`$ is central. $`\square`$

**Claim 2.** For every $`k\in G_f`$, $`\mathfrak f(k)\in K^{\mathrm{lat}}\iff k\in K_0`$.

*Proof.* Let $`J_f`$ be the image of $`J`$ over $`A`$, and let $`J_{\mathrm{std}}`$ and $`J_{\mathrm{lat}}`$ be the filling Gram matrices over $`A`$ in standard and lattice coordinates. Under the standard Bessel indexing, the grading gives the identity on $`\kappa`$, pairs each outer basis vector with its opposite with coefficient $`1`$, and gives the central string vector norm $`-N`$. These are precisely the blocks of the filling form, so $`J_f=J_{\mathrm{std}}`$. The [finite Gram identity](grh_gram_x_fin.md) for the pointed space $`V`$ therefore gives $`x_f^\dagger J_{\mathrm{std}}x_f=1_I`$. The filling's unit $`\bar\pi`$ satisfies $`\bar\pi\bar\pi^\star=N`$, so the [Gram identity in the lattice basis](grh_gram_bessel_lattice_basis.md) gives $`(B^{\mathrm{lat}})^\dagger J_{\mathrm{std}}B^{\mathrm{lat}}=J_{\mathrm{lat}}`$.

Set $`T=\iota(\eta)^{-1}(B^{\mathrm{lat}})^{-1}x_f`$. Since $`\iota(\eta)`$ preserves $`J_{\mathrm{lat}}`$, its inverse does too, and the two Gram identities give
```math
T^\dagger J_{\mathrm{lat}}T=x_f^\dagger J_{\mathrm{std}}x_f=1_I.
```
Thus conjugation by $`T`$ identifies $`G_f=U(1_I)`$ with $`G^{\mathrm{lat}}_f=U(J_{\mathrm{lat}})`$. In particular $`\mathfrak f(k)=TkT^{-1}`$ lies in $`G^{\mathrm{lat}}_f`$, so it suffices to show that $`\mathfrak f(k)\in\mathrm{GL}_I(\widehat{\mathcal O})\iff k\in\mathrm{GL}_I(\widehat{\mathcal O})`$. Now $`\mathrm{GL}_I(\widehat{\mathcal O})`$ is a subgroup of $`\mathrm{GL}_I(A)`$ containing $`k_1`$ and $`k_1^{-1}`$. If $`k`$ lies in it, so does $`k_1kk_1^{-1}=\mathfrak f(k)`$ (Claim 1). Conversely, if $`\mathfrak f(k)`$ lies in it, so does $`k=k_1^{-1}\mathfrak f(k)k_1`$. $`\square`$

**Claim 3.** If $`k\in K_0`$, then $`\mathrm{red}_w(\mathfrak f(k))=\mathrm{red}_w(k)`$ for every chosen place $`(i,w)`$.

*Proof.* By Claims 1 and 2, $`\mathfrak f(k)=k_1kk_1^{-1}`$ with all three factors in $`\mathrm{GL}_I(\widehat{\mathcal O})`$. Since $`\mathrm{red}_w`$ is a group homomorphism and $`\mathrm{red}_w(k_1)=1`$ by the fit,

```math
\mathrm{red}_w(\mathfrak f(k))=\mathrm{red}_w(k_1)\mathrm{red}_w(k)\mathrm{red}_w(k_1)^{-1}=\mathrm{red}_w(k).\qquad\square
```

**Conclusion.** The standard principal level is the [level](../definitions/grh_level_of_2.md) $`K^{\mathrm{std}}=K(\mathbf w,\{1\})`$ for the family $`\mathbf w`$ of all chosen places $`(i,w)`$ and the trivial subgroup $`H=\{1\}\le\mathsf G_S`$. By [membership in the level subgroup](grh_mem_level_of.md),

```math
k\in K^{\mathrm{std}}\iff k\in K_0\ \text{and}\ \mathrm{red}_w(k)=1\ \text{for all }(i,w).
```

The principal level $`K(g)`$ is the image of $`\ker(\mathrm{red})\le K^{\mathrm{lat}}`$ under the inclusion $`K^{\mathrm{lat}}\hookrightarrow G^{\mathrm{lat}}_f`$. Hence, for $`h\in G^{\mathrm{lat}}_f`$,

```math
h\in K(g)\iff h\in K^{\mathrm{lat}}\ \text{and}\ \mathrm{red}_w(h)=1\ \text{for all }(i,w).
```

Apply this to $`h=\mathfrak f(k)`$. By Claim 2, $`\mathfrak f(k)\in K^{\mathrm{lat}}`$ exactly when $`k\in K_0`$. When this holds, Claim 3 gives $`\mathrm{red}_w(\mathfrak f(k))=1\iff\mathrm{red}_w(k)=1`$ for each $`(i,w)`$. Thus the two displayed conditions coincide, and $`k\in K^{\mathrm{std}}\iff\mathfrak f(k)\in K(g)`$. $`\blacksquare`$

## Formalization

```lean
lemma mem_stdPrincipalLevel_iff {k} : k ∈ S.stdPrincipalLevel ↔ X.finiteEquiv k ∈
  S.principalLevel :=
```
