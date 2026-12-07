---
type: lemma
title: "Local character formula for the determinant of an integral finite adelic unitary matrix"
status: draft
source:
  kind: note
depends_on: [grh_mem_kf, grh_local_char_apply_of_is_unit]
uses_definitions: [lib_unitary_group_hermitian_adelic, grh_split_tame_char_chi, grh_split_tame_char, grh_kf]
tags: [lean, lean-source-deps, grh-lean, native]
formal:
  system: lean4
  decl: "SplitTameChar.nu_det_of_mem_Kf"
  module: "Lib.ClassField.HeckeCharacter.LocalCharacters"
  repo: "https://github.com/lsernau/grh-lean"
  rev: "72fead102f663d5c7a407964a13dc0cf9d977207"
  file: "Lib/ClassField/HeckeCharacter/LocalCharacters.lean"
  lines: "36-38"
  statement_hash: "66d9e21e89dd"
  proof_hash: "37d482a3a6b2"
---

## Statement

Let $`E`$ be a CM number field with a chosen complex embedding inducing each infinite place. Let $`I`$ be a finite index set, let $`s\colon I\to\mathbb Z^\times`$ be a sign vector, and let $`\mu\colon V_E^\infty\to\mathbb Z`$ be an integer-valued weight on the infinite places of $`E`$. Fix a [split tame character](../definitions/grh_split_tame_char.md) $`\mathfrak c`$ of weight $`\mu`$, with circle-valued character $`\nu`$ on the norm-one adeles and finite tame support $`S`$. Let $`\chi_{\mathfrak c}\colon\prod_{w\in S}E_w\to\mathbb C`$ be its [associated multiplicative character](../definitions/grh_split_tame_char_chi.md). On a unit tuple $`t`$, it is $`\nu(t/\bar t)`$, where $`t`$ is viewed as an idele with component $`1`$ outside $`S`$. On nonunits it is zero.

Write $`G_f(E,I)=U(1_I)(\mathbb A_{E,f})`$ for the finite adelic unitary group of the identity form and $`K_0(E,I)=G_f(E,I)\cap\mathrm{GL}_I(\widehat{\mathcal O}_E)`$ for its [integral subgroup](../library/platonov_algebraic_groups/definitions/lib_unitary_group_hermitian_adelic.md), where $`\widehat{\mathcal O}_E`$ is the subring of finite adeles integral at every finite place. For $`k\in G_f(E,I)`$, let $`\det_f(k)`$ denote the norm-one adelic determinant of $`(1,k)`$ in the adelic unitary group with form $`\mathrm{diag}(s)`$ at every infinite place and identity form at the finite places. Let $`k_S`$ be the invertible matrix over $`\prod_{w\in S}E_w`$ obtained by evaluating the entries of $`k`$ at the places in $`S`$. If $`k\in K_0(E,I)`$, then, with the circle value on the left viewed in $`\mathbb C`$,

```math
\nu\bigl(\det_f(k)\bigr)=\chi_{\mathfrak c}\bigl(\det k_S\bigr).
```

## Proof

Let $`u=\det_f(k)\in U(1)(\mathbb A_E)`$. Evaluation at each infinite place $`v\in V_E^\infty`$ and projection onto the finite adeles $`\mathbb A_{E,f}`$ are ring homomorphisms and therefore commute with determinants; hence $`u`$ has archimedean components $`u_v=\det(1_I)=1`$ for every $`v\in V_E^\infty`$ and finite part $`u_f=\det k\in\mathbb A_{E,f}`$. Since $`k\in K_0(E,I)`$, the [entrywise characterization of the integral subgroup](grh_mem_kf.md) shows that every entry of $`k`$ lies in the subring $`\widehat{\mathcal O}_E\subseteq\mathbb A_{E,f}`$, so $`u_f=\det k\in\widehat{\mathcal O}_E`$.

Because $`u\in U(1)(\mathbb A_E)`$ has integral finite part, the weight formula of the [split tame character](../definitions/grh_split_tame_char.md) $`\mathfrak c`$ (with tame residue characters $`\psi=(\psi_w)_w`$ indexed by the set $`\Sigma_f`$ of finite places of $`E`$) gives

```math
\nu(u)=\left(\prod_{v\in V_E^\infty}u_v^{\mu(v)}\right)\left(\prod_{w\in\Sigma_f}^{\mathrm f}\psi_w\bigl(\mathrm{red}_w(u_f)\bigr)\right)=\prod_{w\in\Sigma_f}^{\mathrm f}\psi_w\bigl(\mathrm{red}_w(u_f)\bigr),
```

since $`u_v=1`$ for every $`v\in V_E^\infty`$. Moreover, $`u\in U(1)(\mathbb A_E)`$ implies $`u_f\overline{u_f}=1`$, and CM conjugation preserves $`\widehat{\mathcal O}_E`$ (as it permutes the finite places while preserving local valuations), so $`\overline{u_f}\in\widehat{\mathcal O}_E`$. Applying the ring homomorphism $`\mathrm{red}_w\colon\widehat{\mathcal O}_E\to k_w`$ yields $`\mathrm{red}_w(u_f)\mathrm{red}_w(\overline{u_f})=1`$, so $`\mathrm{red}_w(u_f)\in k_w^\times`$ is nonzero for every $`w\in\Sigma_f`$. For $`w\notin S`$, we have $`\psi_w=1`$ (the trivial character on $`k_w`$, equal to $`1`$ on $`k_w^\times`$ and $`0`$ at $`0`$), and hence $`\psi_w(\mathrm{red}_w(u_f))=1`$. Thus the factors different from $`1`$ are supported in the finite set $`S`$, so the finite-support product collapses to

```math
\nu(u)=\prod_{w\in S}\psi_w\bigl(\mathrm{red}_w(u_f)\bigr).
```

Let $`t=(u_f)_S=(u_w)_{w\in S}\in\prod_{w\in S}E_w`$ be the image of $`u_f=\det k`$ under evaluation at $`S`$. Since $`u_f\in\widehat{\mathcal O}_E`$, each component $`u_w`$ lies in the ring of integers $`\mathcal O_w`$ of $`E_w`$, so $`t\in\mathcal O_S=\prod_{w\in S}\mathcal O_w`$. For each $`w\in S`$, its residue $`u_w\bmod\mathfrak m_w=\mathrm{red}_w(u_f)`$ is nonzero in $`k_w`$, so $`u_w`$ is a unit in the local ring $`\mathcal O_w`$; hence $`t`$ is a unit of $`\mathcal O_S`$. By definition, the [associated multiplicative character](../definitions/grh_split_tame_char_chi.md) $`\chi_{\mathfrak c}`$ is the local base-change character $`\xi_{S,0}`$ of exponent $`0`$. Applying the [evaluation of the local base-change character on integral units](grh_local_char_apply_of_is_unit.md) to $`\mathfrak c`$ at exponent $`0`$ and the unit $`t\in\mathcal O_S`$ gives

```math
\chi_{\mathfrak c}\bigl((\det k)_S\bigr)=\chi_{\mathfrak c}(t)=\prod_{w\in S}\psi_w(u_w\bmod\mathfrak m_w)=\prod_{w\in S}\psi_w\bigl(\mathrm{red}_w(u_f)\bigr)=\nu(u).
```

Finally, evaluation at $`S`$ is a ring homomorphism $`\mathbb A_{E,f}\to\prod_{w\in S}E_w`$ and so commutes with determinants, which gives $`(\det k)_S=\det k_S`$ and therefore $`\nu(\det_f(k))=\chi_{\mathfrak c}(\det k_S)`$.

## Formalization

[Pinned Lean declaration](https://github.com/lsernau/grh-lean/blob/72fead102f663d5c7a407964a13dc0cf9d977207/grh-compact/src/Lib/ClassField/HeckeCharacter/LocalCharacters.lean#L36-L38)

```lean
lemma SplitTameChar.nu_det_of_mem_Kf (h : k ∈ Kf ..) : 𝔠.ν.1 (detFin s k) =
  𝔠.χ (atPlaces _ k).1.det := by
  simp [nu_apply_of_integral, IsIntMatrix.det_mem (mem_Kf.1 h), RingHom.map_det, atPlaces]
```
