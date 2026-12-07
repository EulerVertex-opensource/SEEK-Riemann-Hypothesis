---
type: definition
title: "Multiplicative character attached to the tame part of a modulus"
status: draft
depends_on: []
uses_definitions: [grh_fin_place, grh_modulus_places, grh_modulus_residue]
tags: [lean, lean-source-deps, grh-lean, native]
formal:
  system: lean4
  decl: "Modulus.charOfTamePart"
  module: "Lib.ClassField.HeckeCharacter.LevelModulus"
  repo: "https://github.com/lsernau/grh-lean"
  rev: "72fead102f663d5c7a407964a13dc0cf9d977207"
  file: "Lib/ClassField/HeckeCharacter/LevelModulus.lean"
  lines: "70-74"
  statement_hash: "f3b1360b8820"
  proof_hash: "e9f509e2308d"
---

## Statement

Let $`E`$ be a CM number field with ring of integers $`\mathcal O_E`$. For each finite place $`w`$, write $`\mathfrak p_w`$ for the corresponding nonzero prime ideal of $`\mathcal O_E`$ and $`k_w`$ for the residue field of the completion $`E_w`$. Let $`\mathfrak m`$ be a modulus, given by a nonzero ideal $`I\subseteq\mathcal O_E`$ satisfying $`I\subseteq\mathfrak p_w\implies I\nsubseteq\mathfrak p_{\bar w}`$ for every finite place $`w`$, where $`\bar w`$ is the complex-conjugate place, and write $`\mathcal O_E/\mathfrak m=\mathcal O_E/I`$. Write $`w\mid\mathfrak m`$ when $`I\subseteq\mathfrak p_w`$; these are the finite places dividing $`\mathfrak m`$. For every finite place $`w`$ of $`E`$, let $`\psi_w\colon k_w\to\mathbb C`$ be a multiplicative character.

For each $`w\mid\mathfrak m`$, let $`\mathrm{red}^{\mathfrak m}_w\colon\mathcal O_E/\mathfrak m\to k_w`$ be the ring homomorphism induced by the canonical map $`\mathcal O_E\to k_w`$, whose kernel is $`\mathfrak p_w`$. We write $`\prod_{w\mid\mathfrak m}\psi_w`$ for the complex-valued multiplicative character on $`\mathcal O_E/\mathfrak m`$ defined, for every $`x\in\mathcal O_E/\mathfrak m`$, by

```math
\Bigl(\prod_{w\mid\mathfrak m}\psi_w\Bigr)(x)
=\prod_{\substack{w\text{ a finite place of }E\\ I\subseteq\mathfrak p_w}}\psi_w\bigl(\mathrm{red}^{\mathfrak m}_w(x)\bigr).
```

Here a multiplicative character preserves $`1`$ and multiplication and takes the value $`0`$ on every nonunit. The product is finite because $`I`$ is nonzero, and each place dividing $`I`$ occurs once. The empty product is $`1`$. In particular, the unit ideal gives the value $`1`$ at the sole element of the quotient, which is a unit.

## Formalization

[Pinned Lean declaration](https://github.com/lsernau/grh-lean/blob/72fead102f663d5c7a407964a13dc0cf9d977207/grh-compact/src/Lib/ClassField/HeckeCharacter/LevelModulus.lean#L70-L74)

```lean
/-- The multiplicative character x ↦ ∏_{w∣𝔪} ψ_w(x mod w) of O_E/𝔪, for characters ψ_w of the
residue fields. -/
@[simps -isSimp] noncomputable def Modulus.charOfTamePart 𝔪 (ψ : ∀ w : FinPlace E, MulChar (ResField
  w) ℂ) := MulChar.mk ⟨⟨fun x ↦ ∏ᶠ w : places 𝔪, ψ _ (modulusResidue _ w.2 x), by simp⟩, by simp⟩
  (Quot.ind fun _ ↦ (fun ⟨M, _, c⟩ ↦ by simpa [prod_eq_zero_iff, apply_eq_zero_iff] using
  ⟨⟨_, .under .., NeZero.out⟩, le_comap_of_map_le (by simp), algebraMap_ResField_eq_zero.2 c⟩) ∘
  exists_max_ideal_of_mem_nonunits)
```
