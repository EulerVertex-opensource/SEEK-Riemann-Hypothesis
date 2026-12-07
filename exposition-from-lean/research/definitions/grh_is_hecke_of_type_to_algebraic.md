---
type: definition
title: "Algebraic Hecke character obtained by twisting by the finite idèle modulus"
status: draft
source:
  kind: note
depends_on: []
uses_definitions: [grh_cm_type_2, grh_place_embedding]
tags: [lean, grh-lean, kb-fill]
formal:
  system: lean4
  decl: "IsHeckeOfType.toAlgebraic"
  module: "Lib.ClassField.HeckeL.AutCharLFunction"
  repo: "https://github.com/lsernau/grh-lean"
  rev: "72fead102f663d5c7a407964a13dc0cf9d977207"
  file: "Lib/ClassField/HeckeL/AutCharLFunction.lean"
  lines: "24-30"
---

## Statement

Let $`E`$ be a [CM number field with a CM type](../definitions/grh_cm_type_2.md) $`\Phi`$, and write $`\Phi_w`$ for the [chosen complex embedding](../definitions/grh_place_embedding.md) at each infinite place $`w`$. Let $`m \colon (E \hookrightarrow \mathbb{C}) \to \mathbb{Z}`$ satisfy $`m(\Phi_w) + m(\overline{\Phi_w}) = k`$ for a constant $`k \in \mathbb{Z}`$, where $`\overline{\Phi_w}`$ is the conjugate embedding. Set $`n_w = m(\Phi_w) - m(\overline{\Phi_w})`$.

Let $`\psi \colon (\mathbb{A}_{E,f})^\times \to \mathbb{C}^\times`$ be a character of type $`(n_w)_w`$, meaning that $`\ker(\psi)`$ is open and that for every $`x \in E^\times`$, with $`x_f`$ its principal finite idèle,

```math
\psi(x_f)\prod_w \left(\frac{\Phi_w(x)}{|\Phi_w(x)|}\right)^{n_w} = 1.
```

The associated algebraic Hecke character is the pair $`(\theta,m)`$, with infinity type $`m`$ and finite-idèle character

```math
\theta(y) = \psi(y)\left(\sqrt{|y|_f}\right)^k,
```

where $`|y|_f`$ is the product of the normalized finite-place absolute values of $`y`$. The kernel of $`\theta`$ is open because it contains the open subgroup $`\ker(\psi) \cap \widehat{\mathcal{O}}_E^\times`$, on which $`|y|_f = 1`$.

For $`(\theta,m)`$ to be an algebraic Hecke character, $`\theta`$ must also satisfy the principal-idèle relation

```math
\theta(x_f) = \prod_{\sigma : E \hookrightarrow \mathbb{C}} \sigma(x)^{-m(\sigma)}
\qquad (x \in E^\times).
```

The finite-place product formula gives $`|x_f|_f = |\mathrm{N}_{E/\mathbb{Q}}(x)|^{-1} = \prod_w |\Phi_w(x)|^{-2}`$ by the [absolute norm identity](../assets/grh_abs_norm_eq_prod_norm_sq.md). Thus the twist contributes $`|\Phi_w(x)|^{-k}`$ at each $`w`$, and the angular identity gives the phase factor with exponent $`-n_w`$. Using the sum and difference of the two weights, the factor at $`w`$ is

```math
|\Phi_w(x)|^{-k}
\left(\frac{\Phi_w(x)}{|\Phi_w(x)|}\right)^{-n_w}
= \Phi_w(x)^{-m(\Phi_w)}\,\overline{\Phi_w}(x)^{-m(\overline{\Phi_w})}.
```

Multiplying over the conjugate pairs gives the defining relation.

## Formalization

[Pinned Lean declaration](https://github.com/lsernau/grh-lean/blob/72fead102f663d5c7a407964a13dc0cf9d977207/grh-compact/src/Lib/ClassField/HeckeL/AutCharLFunction.lean#L24-L30)

```lean
def IsHeckeOfType.toAlgebraic : AlgHeckeChar E :=
  ⟨(ψ * .toHomUnits ⟨⟨(finIdeleAbs · |>.sqrt), by simp⟩, id (by
  simp [finIdeleAbs])⟩ ^ k, .ofAdd m), (_ ⊓ idelesUnitOff ∅).isOpen_mono (by aesop_cat (add simp
  [finIdeleAbs, ideleAbs_eq_prod_of_v_eq_one])) (H.1.and (isOpen_idelesUnitOff _)), fun x ↦ by
  simp [abs_norm_eq_prod_norm_sq, eq_inv_of_mul_eq_one_left (H.2 x), prod_embeddings_eq_prod_pairs,
    sqrt_prod, ← prod_zpow, ← mul_inv, ← prod_mul_distrib]; congr! 1
  simp [← hk ‹_›, div_zpow, zpow_add₀, zpow_sub₀, field, ← mul_zpow, mul_conj', sq]⟩
```
