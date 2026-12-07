---
type: lemma
title: "Triviality of the norm and Iwahori eigencharacters on residue-order powers of units"
status: draft
source:
  kind: note
depends_on: [grh_apply_eq_one_of_principal_unit]
uses_definitions: [grh_norm_abs_char]
tags: [lean, lean-source-deps, grh-lean, native]
formal:
  system: lean4
  decl: "IsIwahoriEigen.char_pow_q_sub_one_eq_one"
  module: "Lib.GaloisRep.LocalGlobal.EigencharCompatibility"
  repo: "https://github.com/lsernau/grh-lean"
  rev: "72fead102f663d5c7a407964a13dc0cf9d977207"
  file: "Lib/GaloisRep/LocalGlobal/EigencharCompatibility.lean"
  lines: "26-29"
  statement_hash: "965819e10453"
  proof_hash: "186cda122236"
---

## Statement

Let $`E`$ be a CM number field equipped with a chosen complex embedding inducing each infinite place. Let $`n`$ be a finite index set, put $`N=\#n`$, and write $`I=\{0,\ldots,N-1\}`$. Let $`w`$ be a finite place of $`E`$ with $`\bar w\ne w`$, where $`\bar w`$ is the conjugate place. Write $`F=E_w`$, let $`v`$ be its multiplicative valuation, and write $`q`$ for the cardinality of its residue field. Let $`\kappa`$ be a weight, consisting of a map $`\mathbb N\to\mathbb N`$ and an integer determinant exponent at each infinite place. Let $`\xi_i:F^\times\to\mathbb C^\times`$ be multiplicative characters for $`i\in I`$.

Let $`f`$ be an algebraic modular form of weight $`\kappa`$ on the standard definite unitary space, whose Hermitian matrix and adelic point are both the identity. Let $`\rho`$ be the action of $`\mathrm{GL}_N(F)`$ on these forms given by right translation through the split-place embedding, using the chosen numbering of $`n`$. Suppose $`f`$ is nonzero and fixed by the pro-$`p`$ Iwahori subgroup $`I_1`$ of matrices in $`\mathrm{GL}_N(\mathcal O_F)`$ that reduce to upper unitriangular matrices. Suppose also that for every $`t=(t_i)_{i\in I}\in(F^\times)^I`$ with $`v(t_i)\le v(t_j)`$ for $`i\le j`$, the $`I_1`$-average of $`\rho(\mathrm{diag}(t))f`$ is $`\bigl(\prod_{i\in I}\xi_i(t_i)|t_i|_F^{N-1-i}\bigr)f`$, where $`|\cdot|_F=q^{-\mathrm{ord}_F(\cdot)}`$ is the [normalized absolute-value character](../definitions/grh_norm_abs_char.md).

Then for every $`y\in F^\times`$ with $`v(y)=1`$,

```math
\left(|y^{q-1}|_F,\ (\xi_i(y^{q-1}))_{i\in I}\right)=\left(1,\ (1)_{i\in I}\right)
\quad\text{in }\mathbb C^\times\times(\mathbb C^\times)^I.
```

Here $`q-1`$ is a natural-number exponent and $`q\ge 2`$. When $`N=0`$, the family of characters is empty and the conclusion still includes the absolute-value component.

## Proof

Since $`v(y)=1`$, the residue of $`y`$ is a nonzero element of the residue field, which has $`q`$ elements, so by Lagrange's theorem $`y^{q-1}`$ is congruent to $`1`$ modulo the maximal ideal, that is, $`v(y^{q-1}-1)<1`$. The claim then follows from the [triviality of Iwahori eigencharacters on principal units](./grh_apply_eq_one_of_principal_unit.md), applied to $`y^{q-1}`$.

## Formalization

[Pinned Lean declaration](https://github.com/lsernau/grh-lean/blob/72fead102f663d5c7a407964a13dc0cf9d977207/grh-compact/src/Lib/GaloisRep/LocalGlobal/EigencharCompatibility.lean#L26-L29)

```lean
lemma IsIwahoriEigen.char_pow_q_sub_one_eq_one y (h : v y.1 = 1) : normAbsChar.prod (.pi ξ)
  (y ^ (w.q - 1)) = 1 := H.apply_eq_one_of_principal_unit (card_ResField w ▸
  residue_eq_iff_valuation_sub_lt_one.1 (algebraMap_pow_card_pred_eq_one (K := ResField w) (k :=
  ResField w) (.mk0 ⟦⟨_, h.le⟩⟧ (residue_eq_iff_valuation_sub_lt_one.1.mt (by simp [h])))))
```
