---
type: definition
title: "Last-level character of the residual block-triangular group"
status: draft
depends_on: [grh_last_res_level, grh_lift_tame, grh_data_tame_char, grh_place_at, grh_block_number, grh_lift_tame_part]
tags: [lean, lean-source-deps, grh-lean, native]
formal:
  system: lean4
  decl: "Data.lastLevelChar"
  module: "New.Seesaw.GradingsOfY"
  repo: "https://github.com/lsernau/grh-lean"
  rev: "72fead102f663d5c7a407964a13dc0cf9d977207"
  file: "New/Seesaw/GradingsOfY.lean"
  lines: "135-137"
  statement_hash: "19e553f314f1"
  proof_hash: "6ebc45ef03d1"
uses_definitions: []
---

## Statement

Fix parameters $`P`$, admissible data $`D`$ for $`P`$ and a [tame character](grh_data_tame_char.md) $`\vartheta`$ of $`D`$. Let $`m`$ be the number of theta lifts and let $`I_m`$ be the basis index set of $`Y_m`$: the row indices $`I_Y`$ followed by $`m`$ blocks of $`t=5r`$ indices. Let $`\mathsf P_\vartheta`$ be the level places, with index set $`I=I_{\mathrm{ch}}\sqcup I_{\mathrm{tw}}`$ and [place](grh_place_at.md) $`w_x`$ for $`x\in I`$. This place is a chosen place above $`g_0`$ or $`g_1`$ (for $`x\in I_{\mathrm{ch}}`$) or a place of the modulus $`Q`$ of $`\vartheta`$ (for $`x\in I_{\mathrm{tw}}`$). Write $`k_x=k_{w_x}`$ for the residue field at that place.

Let $`L_\vartheta`$ be the [final residue-level subgroup](grh_last_res_level.md) of $`\prod_{x\in I}\mathrm{GL}_{I_m}(k_x)`$. An element $`\kappa=(\kappa_x)`$ lies in $`L_\vartheta`$ if and only if, for every $`x`$, $`\kappa_x`$ is block upper triangular for the level function $`\mathrm{blk}_m`$, the [block number](grh_block_number.md) (block $`0`$ is $`I_Y`$, block $`l`$ is the $`l`$-th added copy), and $`\kappa_x=1`$ when $`x\in I_{\mathrm{ch}}`$ is a chosen place. At twist places only block triangularity is imposed.

For $`0\le l< m`$, set $`\ell=l+1\in\{1,\ldots,m\}`$. Let $`\kappa_{x,\ell\ell}\in\mathrm{GL}_{\{i:\mathrm{blk}_m(i)=\ell\}}(k_x)`$ be the diagonal block of $`\kappa_x`$ at level $`\ell`$. Let $`\mu_{\ell,x}\colon k_x\to\mathbb C`$ be the [tame residue-field character](grh_lift_tame.md) $`\psi^Y_{\vartheta,l,w_x}`$. By definition $`\psi^Y_{\vartheta,l}`$ is the [lifted tame residue-character family](grh_lift_tame_part.md) of $`\vartheta^{\ell}`$ at index $`\ell`$, so at the place $`w_x`$ we have $`\mu_{\ell,x}=\psi^Y_{\vartheta,l,w_x}=\omega_{w_x}^{\ell}\psi_{w_x}^{\ell}`$, where $`(\omega_w)_w`$ is the residue-character family of $`D`$ and $`(\psi_w)_w`$ is the tame residue-character family of $`\vartheta`$ (so $`\psi_{w_x}^{\ell}`$ is the component at $`w_x`$ of the tame family of $`\vartheta^{\ell}`$). The character $`\mu_{\ell,x}`$ is applied as a multiplicative map $`k_x\to\mathbb C`$.

We write $`\chi_\vartheta\colon L_\vartheta\to\mathbb C`$ for the monoid homomorphism

```math
\chi_\vartheta(\kappa)=\prod_{x\in I}\prod_{\ell=1}^{m}\mu_{\ell,x}\bigl(\det\kappa_{x,\ell\ell}\bigr).
```

As a homomorphism it is the pointwise product, in the commutative monoid of homomorphisms $`L_\vartheta\to\mathbb C`$, of the composites: evaluation at $`x`$ (with values in the block-triangular subgroup), then the diagonal block at level $`\ell`$, then the determinant of the underlying matrix, then $`\mu_{\ell,x}`$.

## Formalization

[Pinned Lean declaration](https://github.com/lsernau/grh-lean/blob/72fead102f663d5c7a407964a13dc0cf9d977207/grh-compact/src/New/Seesaw/GradingsOfY.lean#L135-L137)

```lean
/-- The homomorphism `Data.lastResLevel` → ℂ sending κ to the product, over w chosen or in Q and
blocks l ≥ 1, of μ_{l,w}(det κ_{ll}), μ_{l,w} the tame part of μ⁰_l ϑ^l. -/
def Data.lastLevelChar : lastResLevel ϑ →* ℂ := ∏ x, ∏ l : Fin _,
  (liftTame ϑ l _).1.comp (detMonoidHom.comp ((Units.coeHom
  _).comp ((blockHom _ l.succ).comp ((Pi.evalMonoidHom _ x).restrict fun _ ↦ (· x ⟨⟩ |>.1)))))
```
