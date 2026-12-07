---
type: definition
title: "Tameness of a norm-one adelic character at a modulus"
status: draft
depends_on: [grh_cm_type_2, grh_modulus_2, grh_has_weight, grh_aut_char, grh_char_of_tame_part]
uses_definitions: [grh_modulus_places]
tags: [lean, lean-source-deps, grh-lean, native]
formal:
  system: lean4
  decl: "IsTameFor"
  module: "Lib.ClassField.HeckeCharacter.LevelModulus"
  repo: "https://github.com/lsernau/grh-lean"
  rev: "72fead102f663d5c7a407964a13dc0cf9d977207"
  file: "Lib/ClassField/HeckeCharacter/LevelModulus.lean"
  lines: "78-80"
  statement_hash: "d15ddd8f82a6"
  proof_hash: "adf5efaf6588"
---

## Statement

Let $`E`$ be a CM number field equipped with a chosen complex embedding inducing each infinite place. Write $`\mathcal O_E`$ for its ring of integers. A finite place $`w`$ is identified with its nonzero prime ideal in $`\mathcal O_E`$. Write $`k_w`$ for the residue field of the completion at $`w`$ and $`\bar w`$ for the conjugate place.

Let $`\mathfrak m`$ be a modulus, meaning a nonzero ideal of $`\mathcal O_E`$ such that $`\mathfrak m\subseteq w`$ implies $`\mathfrak m\nsubseteq\bar w`$ for every finite place $`w`$. Set $`S_{\mathfrak m}=\{w:\mathfrak m\subseteq w\}`$. Let $`\nu`$ be a continuous circle-valued character of the norm-one adelic group $`U(1)(\mathbb A)`$, trivial on its diagonally embedded rational points. Let $`e`$ be an integer-valued function on the infinite places of $`E`$, and let $`\chi`$ be a complex-valued multiplicative character of $`\mathcal O_E/\mathfrak m`$. A multiplicative character of a ring here is a unital multiplicative map that vanishes on nonunits. Its trivial character takes the value $`1`$ on units and $`0`$ on nonunits.

We say that $`\nu`$ is tame for the modulus $`\mathfrak m`$, the weight $`e`$ and the character $`\chi`$ if and only if $`S_{\mathfrak m}`$ is nonempty and there exists a family of complex-valued multiplicative characters $`\psi_w`$ of $`k_w`$, indexed by all finite places $`w`$, satisfying the following conditions.

1. The set $`\{w:\psi_w\ne 1\}`$ is finite. For every $`u\in U(1)(\mathbb A)`$ whose finite part $`u_f`$ is integral, one has

   $`\displaystyle \nu(u)=\left(\prod_{v\,\mathrm{infinite}}u_v^{e(v)}\right)\left(\prod_{w\,\mathrm{finite}}^{\mathrm{fin}}\psi_w\bigl(\mathrm{red}_w(u_f)\bigr)\right).`$

   Here $`u_v`$ is the complex coordinate at $`v`$, $`\nu(u)`$ is viewed in $`\mathbb C`$, and $`\mathrm{red}_w`$ evaluates the integral finite adele at $`w`$ and reduces it to $`k_w`$.

2. For every finite place $`w`$, one has $`\psi_w\ne 1`$ if and only if $`w\in S_{\mathfrak m}`$.

3. For every $`x\in\mathcal O_E/\mathfrak m`$, one has

   $`\displaystyle \chi(x)=\prod_{w\in S_{\mathfrak m}}^{\mathrm{fin}}\psi_w\bigl(\rho_w(x)\bigr),`$

   where $`\rho_w\colon\mathcal O_E/\mathfrak m\to k_w`$ is the reduction map induced by $`\mathcal O_E\to k_w`$.

The notation $`\prod^{\mathrm{fin}}`$ denotes the product over the indices where the factor differs from $`1`$, with value $`1`$ if that set is infinite.


## Formalization

[Pinned Lean declaration](https://github.com/lsernau/grh-lean/blob/72fead102f663d5c7a407964a13dc0cf9d977207/grh-compact/src/Lib/ClassField/HeckeCharacter/LevelModulus.lean#L78-L80)

```lean
/-- 𝔪 ≠ (1), ν has weight e and tame part (ψ_w) nontrivial exactly at the primes w dividing 𝔪,
and χ = ∏ψ_w on O_E/𝔪. -/
def IsTameFor {E : Type} [Field E] [CMType E]
    (𝔪 : Modulus E) (ν : AutChar E) e (χ : MulChar 𝔪.ResRing ℂ) :=
  Nonempty 𝔪.places ∧ ∃ ψ, ν.HasWeight e ψ ∧ (∀ w, ψ w ≠ 1 ↔ w ∈ 𝔪.places) ∧ χ = 𝔪.charOfTamePart ψ
```
