---
type: definition
title: "Auxiliary level character from twist-place block determinants"
status: draft
depends_on: [grh_aux_level, grh_aux_pair_2, grh_place_at]
tags: [lean, lean-source-deps, grh-lean, native]
formal:
  system: lean4
  decl: "AuxPair.auxLevelChar"
  module: "New.Rows.StackedDeterminants"
  repo: "https://github.com/lsernau/grh-lean"
  rev: "72fead102f663d5c7a407964a13dc0cf9d977207"
  file: "New/Rows/StackedDeterminants.lean"
  lines: "92-94"
  statement_hash: "29d821c16349"
  proof_hash: "3a7438b6c0d8"
uses_definitions: []
---

## Statement

Let $`E`$ be a CM number field with a chosen complex embedding inducing each infinite place, let $`r`$ and $`n`$ be finite index sets, and let $`O`$ be an [auxiliary pair](grh_aux_pair_2.md) for $`(E,r,n)`$. Write $`S_O`$ for the level places of $`O`$ and $`u_O\colon r\hookrightarrow n`$ for its injection. For each finite place $`w`$, let $`k_w`$ be the residue field of the completion $`E_w`$, and let $`\psi_w\colon k_w\to\mathbb C`$ be the residue-field multiplicative character in the tame part of the character $`\mu`$ of $`O`$.

The domain $`H=\bar K_{S_O,u_O}`$ is the [auxiliary level](grh_aux_level.md), the subgroup of families $`g=(g_a)_a`$ indexed by $`a\in I_{\mathrm{ch}}\sqcup I_{\mathrm{tw}}`$, the disjoint union of the index sets of the chosen and twist places, with $`g_a\in\mathrm{GL}_n(k_{w_a})`$, where $`w_a`$ is the [family of level places](grh_place_at.md). At a chosen index, the matrix fixes each standard basis vector indexed by $`u_O(r)`$. At a twist index, it preserves the span of the standard basis vectors indexed by $`n\setminus u_O(r)`$.

For $`i\in I_{\mathrm{tw}}`$, let $`w^{\mathrm{tw}}_i`$ be the twist place with index $`i`$, let $`g_i`$ be the component of $`g`$ at the image of $`i`$ in the disjoint union, and let $`B_i(g)`$ be the $`r\times r`$ matrix with entries $`B_i(g)_{ab}=(g_i)_{u_O(a),u_O(b)}`$ for $`a,b\in r`$. This block represents the induced automorphism on the quotient by the preserved coordinate subspace, so its determinant is nonzero. We write $`\bar\chi_O`$ for the following function, regarded as a monoid homomorphism from $`H`$ to $`\mathbb C`$ under multiplication.

```math
\bar\chi_O(g)=\prod_{i\in I_{\mathrm{tw}}}(\psi_{w^{\mathrm{tw}}_i}^{-1})\bigl(\det B_i(g)\bigr).
```

Here $`\psi_{w^{\mathrm{tw}}_i}^{-1}`$ is the inverse multiplicative character, whose value at a nonzero argument is the reciprocal of the original character value. An empty product is $`1`$, and the determinant of an empty block is $`1`$. As a monoid homomorphism, it satisfies $`\bar\chi_O(1_H)=1`$ and $`\bar\chi_O(gh)=\bar\chi_O(g)\bar\chi_O(h)`$ for all $`g,h\in H`$.


## Formalization

[Pinned Lean declaration](https://github.com/lsernau/grh-lean/blob/72fead102f663d5c7a407964a13dc0cf9d977207/grh-compact/src/New/Rows/StackedDeterminants.lean#L92-L94)

```lean
/-- The character g ↦ ∏_{w∈Q} ψ_w⁻¹(det g_{w,00}) of `auxLevel`, with ψ the tame part of μ and
g_{w,00} the block of g_w with rows and columns indexed by `O.incl`. -/
def auxLevelChar : auxLevel O.1 O.incl →* ℂ :=
  ⟨⟨fun g ↦ ∏ i, O.ψ⁻¹ _ ((g.1 (inr i)).1.submatrix O.incl O.incl).det,
  by bound⟩, fun g ↦ by simp [submatrix_mul_of_mem_rangeParabolic _ (g.2 (.inr _) ⟨⟩), -elim_inr]⟩
```
