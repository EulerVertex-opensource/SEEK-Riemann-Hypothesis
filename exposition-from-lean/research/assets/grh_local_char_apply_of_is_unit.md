---
type: lemma
title: "Evaluation of the local base-change character on integral units"
status: draft
source:
  kind: note
depends_on: []
uses_definitions: [grh_local_char_2, grh_split_tame_char, grh_has_weight, grh_residue_at_2]
tags: [lean, lean-source-deps, grh-lean, native]
formal:
  system: lean4
  decl: "SplitTameChar.localChar_apply_of_isUnit"
  module: "Lib.ClassField.HeckeCharacter.LineParabolic"
  repo: "https://github.com/lsernau/grh-lean"
  rev: "72fead102f663d5c7a407964a13dc0cf9d977207"
  file: "Lib/ClassField/HeckeCharacter/LineParabolic.lean"
  lines: "110-115"
  statement_hash: "5d7609f2bc1d"
  proof_hash: "81f80aaf3123"
---

## Statement

Let $`E`$ be a CM number field equipped with a CM type, meaning a chosen complex embedding inducing each infinite place. Let $`\mu`$ be an integer-valued function on the infinite places of $`E`$, and let $`\mathfrak c=(\nu,\psi,S,\ldots)`$ be a [split tame character](../definitions/grh_split_tame_char.md) of weight $`\mu`$. Thus $`\nu`$ is a continuous circle-valued character of the norm-one adeles, trivial on rational points, and $`\psi=(\psi_w)_w`$ is a family of complex-valued multiplicative characters of the residue fields such that $`\nu`$ [has weight](../definitions/grh_has_weight.md) $`\mu`$ with tame residue characters $`\psi`$. The finite set $`S`$ is nonempty and disjoint from its conjugate, $`\psi_w\ne 1`$ exactly when $`w\in S`$, and $`\mu(v)>0`$ at every infinite place $`v`$.

Write $`E_w`$ for the completion at $`w`$, $`\mathcal O_w`$ for its ring of integers, and $`k_w`$ for its residue field. Put $`R=\prod_{w\in S}E_w`$ and $`\mathcal O_S=\prod_{w\in S}\mathcal O_w\subseteq R`$. Let $`\xi=\mathrm{BC}(\nu)`$ be the Hecke character given on ideles by $`\xi(x)=\nu(x/\bar x)`$. Write $`\xi_{S,k}`$ for the [multiplicative character](../definitions/grh_local_char_2.md) on $`R`$ defined on units $`t=(t_w)_w`$ by the product of the factors $`\xi_f([t_w]_w)(\sqrt{\lVert t_w\rVert_w})^k`$, where $`\xi_f`$ is the finite part and the finite idele $`[t_w]_w`$ has component $`t_w`$ at $`w`$ and $`1`$ elsewhere. Its value on nonunits is $`0`$.

For every $`k\in\mathbb Z`$ and every $`u\in\mathcal O_S`$, if $`u`$ is a unit of $`\mathcal O_S`$, then, as an equality in $`\mathbb C`$,
```math
\xi_{S,k}(u)=\prod_{w\in S}\psi_w(u_w\bmod\mathfrak m_w),
```
where the argument on the left is the image of $`u`$ in $`R`$, and $`\mathfrak m_w`$ is the maximal ideal of $`\mathcal O_w`$.

## Proof

For a unit $`u`$, each $`u_w`$ has valuation $`1`$, so every factor $`(\sqrt{\lVert u_w\rVert_w})^k`$ equals $`1`$ and $`\xi_{S,k}(u)=\prod_{w\in S}\xi_f([u_w]_w)`$. For $`w\in S`$ we have $`\bar w\notin S`$, so $`w`$ is split and $`\psi_{\bar w}=1`$. The value $`\xi_f([u_w]_w)=\nu([u_w]_w/\overline{[u_w]_w})`$ is then given by the weight formula on a norm-one idele with archimedean part $`1`$ and integral finite part, which yields $`\psi_w(u_w\bmod\mathfrak m_w)`$.

## Formalization

[Pinned Lean declaration](https://github.com/lsernau/grh-lean/blob/72fead102f663d5c7a407964a13dc0cf9d977207/grh-compact/src/Lib/ClassField/HeckeCharacter/LineParabolic.lean#L110-L115)

```lean
lemma localChar_apply_of_isUnit k u (hu : IsUnit u) : localChar 𝔠.S 𝔠.ν.baseChange k u.1 = ∏ i,
  𝔠.ψ _ (residueAt i u) := by
  erw [ofUnitHom_coe _ (hu.map O.subtype).unit, ← isIntegralUnit_iff_isUnit,
    isIntegralUnit_iff_v_eq_one] at *
  simp [FinitePlace.norm_def, *]; congr!
  apply_rules [𝔠.hasWeight.baseChange_finPart_locIdele] <;> grind [SplitTameChar]
```
