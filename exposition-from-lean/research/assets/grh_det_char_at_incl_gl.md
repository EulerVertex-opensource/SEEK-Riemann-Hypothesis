---
type: lemma
title: "The twisted determinant character is trivial on integral general linear groups"
status: draft
source:
  kind: note
depends_on: [grh_char_unramified_at_upsilon]
uses_definitions: [lib_base_change_u1_gl1, grh_det_char_at, grh_space_char, grh_local_char_2, grh_weil_data]
tags: [lean, lean-source-deps, grh-lean, native]
formal:
  system: lean4
  decl: "IsSplitLevel.detCharAt_inclGL"
  module: "New.Seesaw.NamesAtSplitLevel"
  repo: "https://github.com/lsernau/grh-lean"
  rev: "72fead102f663d5c7a407964a13dc0cf9d977207"
  file: "New/Seesaw/NamesAtSplitLevel.lean"
  lines: "441-445"
  statement_hash: "23b703255391"
  proof_hash: "1112b02f9273"
---

## Statement

Let $`E`$ be a CM number field with a chosen complex embedding inducing each infinite place and with a [Weil datum](../definitions/grh_weil_data.md) $`\mathcal W_E`$ whose splitting character is $`\upsilon`$. Let $`n`$ be a finite matrix index set, and let $`P`$ be a finite set of finite places of $`E`$. For $`w\in P`$, write $`E_w`$ for the completion and $`\mathcal O_w`$ for its valuation ring. Let $`a`$ be a continuous circle-valued character of the norm-one adeles of $`E`$, trivial on the rational norm-one points. Assume its [base-change](../library/rogawski_automorphic_representations_unitary/definitions/lib_base_change_u1_gl1.md) Hecke character $`\mathrm{BC}(a)(x)=a(x/\bar x)`$ is unramified at every $`w\in P`$, meaning that its local component is trivial on $`\mathcal O_w^\times`$.

For every $`i,k\in\mathbb N`$ and every $`g\in\mathrm{GL}_n(\prod_{w\in P}\mathcal O_w)`$, let $`g_w`$ be the image of $`g`$ over $`E_w`$ and put $`\chi=\chi_{a,i}=\mathrm{BC}(a)(\upsilon^{-1})^i`$, the [twisted base change](../definitions/grh_space_char.md) of $`a`$. Then

```math
\prod_{w\in P}\chi_w(\det g_w)\,|\det g_w|_w^{-k/2}=1\quad\text{in }\mathbb C^\times.
```

Here $`\chi_w`$ is obtained by evaluating $`\chi`$ on the idele with the given entry at $`w`$ and $`1`$ at all other places, and $`|\cdot|_w`$ is the normalized local absolute value. The empty product is $`1`$.

## Proof

Fix $`i,k`$ and $`g`$ as in the statement. The determinant of $`g`$ is a unit in $`\mathcal O_P=\prod_{w\in P}\mathcal O_w`$, since its inverse is $`\det(g^{-1})`$. The inclusion $`\mathrm{GL}_n(\mathcal O_P)\subseteq\mathrm{GL}_n(E_P)`$, with $`E_P=\prod_{w\in P}E_w`$, applies the inclusion of $`\mathcal O_P`$ into $`E_P`$ entrywise. Determinants commute with this inclusion and with the coordinate projections, so the component of the resulting determinant at $`w`$ is $`d_w=\det g_w`$. By the identification of integral units with the units of the distinguished subring and the valuation criterion for integral units, each $`d_w`$ has multiplicative valuation $`v_w(d_w)=1`$. It is nonzero because it is a unit in $`E_w`$. Thus the formula for the norm of a nonzero element of a finite-place completion gives $`|d_w|_w=q_w^0=1`$, where $`q_w`$ is the residue-field cardinality. In particular, the norm factor $`(\sqrt{|d_w|_w})^{-k}`$ in the [local character](../definitions/grh_local_char_2.md) $`\chi_{P,-k}`$ equals $`1`$.

By the hypothesis and the definition of unramifiedness, the local component of $`\mathrm{BC}(a)`$ takes the value $`1`$ at $`d_w`$. The same holds for $`\upsilon`$, since [the splitting character is unramified at every finite place](grh_char_unramified_at_upsilon.md). Restriction to a local component preserves multiplication and inversion, so the definition of $`\chi_{a,i}`$ gives $`\chi_w(d_w)=1\cdot(1^{-1})^i=1`$. By the definitions of the [norm-twisted determinant character](../definitions/grh_det_char_at.md) $`(\chi\lvert\cdot\rvert^{-k/2})_P\circ\det`$ and of $`\chi_{P,-k}`$, the determinant character is the product over $`P`$ of these local character values times the corresponding norm factors. Every factor is $`1`$, so the product is $`1`$, including when $`P`$ is empty.

## Formalization

[Pinned Lean declaration](https://github.com/lsernau/grh-lean/blob/72fead102f663d5c7a407964a13dc0cf9d977207/grh-compact/src/New/Seesaw/NamesAtSplitLevel.lean#L441-L445)

```lean
/-- Let χ(x) = a(x/x̄)υ(x)^(−i), with a(x/x̄) unramified at each w in P. Then
∏_{w∈P} χ_w(det g)·|det g|_w^(−k/2) = 1 for every k and every g in ∏_{w∈P} GL_n(O_w). -/
lemma detCharAt_inclGL (c : ∀ w ∈ P, CharUnramifiedAt a.baseChange.finPart w) i k (g : GL n _) :
    detCharAt (a.spaceChar i) k (inclGL (P := P) g) = 1 := by
  have := isIntegralUnit_iff_v_eq_one.1 (isIntegralUnit_iff_isUnit.2 g.det.isUnit)
  ext; simp_all [localChar, g.map_det, norm_locField_eq_q_zpow, CharUnramifiedAt, AutChar.spaceChar,
    charUnramifiedAt_upsilon ..]
```
