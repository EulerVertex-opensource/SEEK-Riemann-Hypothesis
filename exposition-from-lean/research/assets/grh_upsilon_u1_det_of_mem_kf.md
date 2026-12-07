---
type: lemma
title: "The norm-one splitting character is trivial on determinants from the integral finite adelic unitary subgroup"
status: draft
source:
  kind: note
depends_on: []
uses_definitions: [lib_unitary_group_hermitian_adelic, grh_cm_type_2, grh_weil_data, grh_upsilon_u1, grh_kf]
tags: [lean, filled-from-lean]
formal:
  system: lean4
  decl: "upsilonU1_det_of_mem_Kf"
  module: "Lib.ClassField.HeckeCharacter.LocalCharacters"
  repo: "https://github.com/lsernau/grh-lean"
  rev: "72fead102f663d5c7a407964a13dc0cf9d977207"
  file: "Lib/ClassField/HeckeCharacter/LocalCharacters.lean"
  lines: "13-14"
---

## Statement

Let $`E`$ be a [CM number field with a chosen complex embedding inducing each infinite place](../definitions/grh_cm_type_2.md), and let $`\mathcal W_E`$ be a [Weil datum](../definitions/grh_weil_data.md) on $`E`$. Let $`n`$ be a finite index set, let $`s\colon n\to\mathbb Z^\times`$ be a sign vector, and let $`k\in G_f(E,n)`$, the [finite adelic unitary group](../library/platonov_algebraic_groups/definitions/lib_unitary_group_hermitian_adelic.md). Write $`\det_f\colon G_f(E,n)\to U(1)(\mathbb A)`$ for the determinant $`\det_f(g)=\det(1,g)`$ in the [adelic unitary group](../definitions/grh_g.md) $`G(E,s)`$, and $`\upsilon_{U(1)}`$ for the [restriction of the splitting character to the norm-one ideles](../definitions/grh_upsilon_u1.md). If $`k`$ lies in the [integral subgroup](../definitions/grh_kf.md) $`K_0(E,n)`$ (denoted $`K_f(E,n)`$ in the definition), then

```math
\upsilon_{U(1)}\bigl(\det_f(k)\bigr)=1.
```

## Proof

The determinant of an integral unitary matrix is a unit idele with archimedean components $`1`$, and the splitting character of the [Weil datum](../definitions/grh_weil_data.md) is $`1`$ on such ideles.

Let $`k\in K_0(E,n)`$ and $`d=\det k\in\mathbb A_{E,f}`$. The entries of $`k`$ lie in $`\widehat{\mathcal O}_E`$, so $`d\in\widehat{\mathcal O}_E`$. Since $`k`$ is unitary, taking determinants in its defining relation gives $`\bar d\,d=1`$, and $`\bar d\in\widehat{\mathcal O}_E`$ because the involution preserves $`\widehat{\mathcal O}_E`$; hence $`d\in\widehat{\mathcal O}_E^\times`$. The element $`\det_f(k)=\det(1,k)\in U(1)(\mathbb A_E)`$ has archimedean components $`\det(1)=1`$ and finite part $`d`$.

By the definition of the [restriction of the splitting character to the norm-one ideles](../definitions/grh_upsilon_u1.md), $`\upsilon_{U(1)}(\det_f(k))=\upsilon(\eta(\det_f(k)))`$, where $`\eta(\det_f(k))`$ is the idele with the same components as $`\det_f(k)`$. Its finite part $`d`$ lies in $`\widehat{\mathcal O}_E^\times`$, so the defining property of the splitting character in the Weil datum gives

```math
\upsilon_{U(1)}\bigl(\det_f(k)\bigr)=\prod_{w\ \mathrm{infinite}}\frac{1}{|1|}=1 .
```

## Formalization

```lean
@[simp] lemma upsilonU1_det_of_mem_Kf [WeilData E] : k ∈ Kf .. → upsilonU1.1 (detFin s k) = 1
```
