---
type: lemma
title: "Weights of the splitting character on the norm-one torus and its rank twists"
status: draft
source:
  kind: note
depends_on: [grh_upsilon_eq_prod_mul_of_v_eq]
uses_definitions: [grh_weil_data, grh_upsilon_u1, grh_has_weight, grh_rank_twist, grh_splitting_char]
tags: [lean, grh-lean, instance-node]
formal:
  system: lean4
  decl: "WeilData.upsilonU1_hasWeight"
  module: "Lib.ClassField.HeckeCharacter.SplittingCharOnU1"
  repo: "https://github.com/lsernau/grh-lean"
  rev: "72fead102f663d5c7a407964a13dc0cf9d977207"
  file: "Lib/ClassField/HeckeCharacter/SplittingCharOnU1.lean"
  lines: "43-58"
---

## Statement

**Setting.** Let $`E`$ be a CM field with a CM type and [Weil datum](../definitions/grh_weil_data.md). Write $`\eta`$ for the [restriction of its splitting character to the norm-one ideles](../definitions/grh_upsilon_u1.md). For a continuous circle-valued character $`\mu`$ of the norm-one ideles trivial on rational points, say that $`\mu`$ has [weight](../definitions/grh_has_weight.md) $`e`$ and tame part $`\psi`$ if the residue-field characters $`\psi_w`$ are trivial except at finitely many finite places and, for every norm-one adele $`u`$ with integral finite component $`u_f`$,
```math
\mu(u)=\prod_{v\mid\infty}u_v^{e(v)}\ \prod_{w\nmid\infty}^{\mathrm{fin}}\psi_w(\mathrm{red}_w u_f).
```
The values on both sides are read in $`\mathbb C`$. The exponents are integers. Here $`\mathrm{red}_w`$ is reduction to the residue field at $`w`$, and $`1`$ as a tame part means the trivial multiplicative character at every place (one on units and zero at zero).

1. The character $`\eta`$ has constant weight $`1`$ and tame part $`1`$.
2. For every $`z\in\mathbb Z`$, the pointwise integer power $`\eta^z`$ has constant weight $`z`$ and tame part $`1`$.
3. For every $`n\in\mathbb N`$, the pointwise natural power $`\eta^n`$ has constant weight $`(n:\mathbb Z)`$ and tame part $`1`$.
4. If $`\mu`$ has weight $`e`$ and tame part $`\psi`$, then $`\mu\,\eta^n`$ has weight $`v\mapsto (n:\mathbb Z)+e(v)`$ and tame part $`\psi`$, for every $`n\in\mathbb N`$.
5. For a finite index set $`I`$, put $`k=\lfloor |I|/2\rfloor\in\mathbb N`$. If $`\mu`$ has weight $`e`$ and tame part $`\psi`$, its [rank twist](../definitions/grh_rank_twist.md) $`\mu\,\eta^k`$ has weight $`v\mapsto (k:\mathbb Z)+e(v)`$ and tame part $`\psi`$.

## Proof

1. If $`u_f`$ is integral, so is $`\bar u_f=u_f^{-1}`$. Thus $`u_f`$ is an integral unit and every reduction is nonzero. The [unit formula for the splitting character](../definitions/grh_splitting_char.md) gives $`\eta(u)=\prod_v u_v/|u_v|`$. Since $`u_v\bar u_v=1`$, this is $`\prod_v u_v`$. Equivalently, apply the [formula for matching finite valuations](grh_upsilon_eq_prod_mul_of_v_eq.md) with the finite idele $`1`$. Every trivial residue character takes value one here, and its ramification set is empty.
2. Taking the $`z`$th power of a character with weight $`e`$ and tame part $`\psi`$ multiplies each weight by $`z`$ and raises each tame character to $`z`$. This follows by taking powers in the product formula on integral units. Apply this rule to part 1.
3. The integer power at the image of $`n`$ in $`\mathbb Z`$ equals the natural power at $`n`$. Apply part 2.
4. Multiply the weight formulas for $`\mu`$ and for $`\eta^n`$ from part 3. Weights add pointwise, and multiplication by the trivial tame character preserves $`\psi`$.
5. The defining exponent of the rank twist is the natural quotient $`k`$. Substitute $`k`$ for $`n`$ in part 4.

## Formalization

[Parts 1–5, lines 43–58](https://github.com/lsernau/grh-lean/blob/72fead102f663d5c7a407964a13dc0cf9d977207/grh-compact/src/Lib/ClassField/HeckeCharacter/SplittingCharOnU1.lean#L43-L58)

```lean
instance upsilonU1_hasWeight : upsilonU1.HasWeight (E := E) 1 1 :=
  ⟨by simp, fun _ h ↦ (υ_unit _ ⟨h, star_mem_Ô h⟩).trans (by simp)⟩

instance hasWeight_upsilonU1_zpow z :
  (upsilonU1 ^ z : AutChar E).HasWeight (fun _ ↦ z) 1 := by simpa using! upsilonU1_hasWeight.zpow z

instance hasWeight_upsilonU1_pow (n : ℕ) : (upsilonU1 ^ n : AutChar E).HasWeight (fun _ ↦ n) 1 :=
  hasWeight_upsilonU1_zpow n

instance _root_.AutChar.HasWeight.mul_upsilonU1_pow [h : μ.HasWeight e ψ] (n : ℕ) : (μ * upsilonU1 ^
  n).HasWeight (n + e ·) ψ := by simpa [add_comm] using! h.mul (hasWeight_upsilonU1_pow n)

/-- The twist `rankTwist μ n` of μ by a power of υ restricted to U(1) has the weight of `μ` raised
by `⌊card n / 2⌋` and the tame part of `μ`. -/
instance _root_.AutChar.HasWeight.hasWeight_rankTwist [h : μ.HasWeight e ψ] {n} [Fintype n] :
    (_root_.rankTwist μ n).HasWeight ((Fintype.card n / 2 : ℕ) + e ·) ψ := h.mul_upsilonU1_pow _
```
