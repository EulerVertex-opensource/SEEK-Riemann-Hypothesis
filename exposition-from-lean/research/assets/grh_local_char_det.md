---
type: lemma
title: "Evaluation of the Local Character on a Finite Adelic Determinant"
status: draft
source:
  kind: note
depends_on: [grh_det_on_eq_prod]
uses_definitions: [lib_unitary_group_hermitian_adelic, grh_local_char_2, grh_det_on_2, grh_gf_at_place]
tags: [lean, lean-source-deps, grh-lean, native]
formal:
  system: lean4
  decl: "localChar_det"
  module: "Lib.ClassField.HeckeCharacter.LocalCharacters"
  repo: "https://github.com/lsernau/grh-lean"
  rev: "72fead102f663d5c7a407964a13dc0cf9d977207"
  file: "Lib/ClassField/HeckeCharacter/LocalCharacters.lean"
  lines: "25-30"
  statement_hash: "38a7c067ddd1"
  proof_hash: "212438b711d0"
---

## Statement

Let $`E`$ be a CM number field equipped with a choice, for each infinite place, of a complex embedding inducing that place. Let $`n`$ be a finite index set and $`P`$ a finite set of finite places of $`E`$. Write $`E_w`$ for the completion at $`w`$ and $`R_P=\prod_{w\in P}E_w`$. For every unitary Hecke character $`\xi`$ of $`E`$, every $`k\in\mathbb Z`$, and every $`g\in G_f(E,n)`$, let $`g_P\in\mathrm{GL}_n(R_P)`$ be the entrywise image of $`g`$ at the places in $`P`$. Here $`G_f(E,n)`$ is the [finite adelic unitary group](../library/platonov_algebraic_groups/definitions/lib_unitary_group_hermitian_adelic.md), consisting of the invertible matrices over the finite adeles of $`E`$ satisfying $`g^*g=I`$, with $`g^*`$ the conjugate transpose. Let $`d=\det_P(g)`$ be the [determinant idele supported](../definitions/grh_det_on_2.md) on $`P`$, with component $`\det(g_w)`$ at $`w\in P`$ and component $`1`$ at every other place, where $`g_w`$ is the image of $`g`$ in $`\mathrm{GL}_n(E_w)`$. Let $`\xi_{P,k}`$ be the [local character](../definitions/grh_local_char_2.md) $`t\mapsto\xi(t)\lvert t\rvert^{k/2}`$ of $`R_P`$ and $`\lvert\cdot\rvert_{\mathbb A}`$ the idele norm. Then

```math
\xi_{P,k}(\det g_P)
=\xi(d)\,\bigl(\sqrt{\lvert d\rvert_{\mathbb A}}\bigr)^k
\quad\text{in }\mathbb C.
```

The square root is real and is viewed in $`\mathbb C`$ before taking the integer power. The circle value $`\xi(d)`$ is also viewed in $`\mathbb C`$.

## Proof

The unit $`\det g_P`$ has component $`t_w=\det(g_w)`$ at each $`w\in P`$, since ring homomorphisms commute with determinants. So by definition $`\xi_{P,k}(\det g_P)=\prod_{w\in P}\xi(d_w)\,(\sqrt{\lVert t_w\rVert_w})^k`$, where $`d_w`$ is the idele with component $`t_w`$ at $`w`$ and $`1`$ elsewhere. Since $`d=\prod_{w\in P}d_w`$, and $`\xi`$ and the idele norm are multiplicative with $`\lvert d_w\rvert_{\mathbb A}=\lVert t_w\rVert_w>0`$, the product equals $`\xi(d)\,(\sqrt{\lvert d\rvert_{\mathbb A}})^k`$.

## Formalization

[Pinned Lean declaration](https://github.com/lsernau/grh-lean/blob/72fead102f663d5c7a407964a13dc0cf9d977207/grh-compact/src/Lib/ClassField/HeckeCharacter/LocalCharacters.lean#L25-L30)

```lean
/-- For finite adelic unitary g, `localChar` P ξ k at the determinant of the P-components
of g equals ξ(d)|d|^{k/2}, d the idele that is det g at P and 1 elsewhere. -/
@[simp] lemma localChar_det ξ k (g : Gf E n) :
    localChar P ξ k (atPlaces P g).1.det = ξ.1 (detOn P g.1) * √(ideleAbs (detOn P g.1)) ^ k := by
  erw [detOn_eq_prod, ← prod_attach, MulChar.ofUnitHom_coe _ (atPlaces P g).det,
    ← Circle.coeHom_apply]
  simp [g.1.map_det, atPlaces, atPlace, Real.sqrt_prod, ideleAbs_locFullIdele, prod_zpow]
  tauto
```
