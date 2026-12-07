---
type: lemma
title: "Matrix-entry criterion for membership in the Bessel subgroup"
status: draft
source:
  kind: note
depends_on: [grh_form_adjoint_apply, grh_form_adjoint_rat_coord_matrix_mul, grh_grade_of_string_reversal, grh_mem_bessel_group_iff_sub_one]
uses_definitions: [grh_bessel_group, grh_grade_of, grh_rat_coord_matrix, grh_string_reversal, grh_to_adele_2, grh_space_2, grh_grading_2, grh_graded_gram]
tags: [lean, lean-source-deps, grh-lean, native]
formal:
  system: lean4
  decl: "Grading.mem_besselGroup_iff"
  module: "Lib.Weil.Periods.FiniteBesselGroup"
  repo: "https://github.com/lsernau/grh-lean"
  rev: "72fead102f663d5c7a407964a13dc0cf9d977207"
  file: "Lib/Weil/Periods/FiniteBesselGroup.lean"
  lines: "96-102"
  statement_hash: "17ab382d001a"
  proof_hash: "0f1172dd1a7f"
---

## Statement

Let $`E`$ be a CM number field with a chosen complex embedding inducing each infinite place. Write $`\mathbb A_E`$ for its adele ring and $`\iota:E\to\mathbb A_E`$ for the [diagonal embedding](../definitions/grh_to_adele_2.md) given by these choices. Let $`I`$ and $`X`$ be finite sets, let $`s\in\mathbb N`$, let $`\varepsilon:I\to\mathbb Z^\times`$, and let $`N\in E`$. Define $`G(E,\varepsilon)`$ as the product of a copy of $`U_{\mathbb C}(\mathrm{diag}\varepsilon)`$ at each infinite place and $`U_{\mathbb A_{E,f}}(1)`$ on the finite adeles. Here $`U_R(Q)`$ consists of the invertible matrices $`u`$ over $`R`$ satisfying $`u^*Qu=Q`$, where $`*`$ denotes conjugate transpose, and $`1`$ is the identity matrix.

Let $`V=(J,x)`$ be a [space](../definitions/grh_space_2.md) of signs $`\varepsilon`$, with $`J`$ an $`I\times I`$ matrix over $`E`$ and $`x\in\mathrm{GL}_{I}(\mathbb A_E)`$ such that $`x^*\iota(J)x`$ is $`\mathrm{diag}\varepsilon`$ at each infinite place and the identity on the finite adeles. Let $`Y`$ be a [grading](../definitions/grh_grading_2.md) of $`V`$ with parameter $`N`$, given by a bijection $`e:X\sqcup\{0,\dots,s-1\}\to I`$, the equality $`J=J_{e,N}`$, and a specified $`c\in E`$ with $`c\ne0`$ and $`\bar c=c`$, where $`N\ne0`$ and $`\bar N=N`$. The [graded Gram matrix](../definitions/grh_graded_gram.md) $`J_{e,N}`$ has the identity on the $`X`$-block and zero mixed blocks. Its string-block entry at $`(a,b)`$ is zero unless $`a+b+1=s`$, and on that antidiagonal it is $`-N`$ when $`a=b`$ and $`1`$ otherwise.

Call $`i\in I`$ a string index if $`e^{-1}(i)`$ belongs to the summand $`\{0,\dots,s-1\}`$. Let $`\mathrm{gr}_Y(i)`$ be its [integer grade](../definitions/grh_grade_of.md), equal to $`0`$ on the $`X`$-summand and $`s-1-2a`$ on the string index corresponding to $`a\in\{0,\dots,s-1\}`$. For $`g\in G(E,\varepsilon)`$, let $`M_V(g)=xgx^{-1}`$ be its [matrix in rational coordinates](../definitions/grh_rat_coord_matrix.md), with entries in $`\mathbb A_E`$. Then $`g`$ lies in the [Bessel subgroup](../definitions/grh_bessel_group.md) $`B_Y`$ if and only if, for every $`i,k\in I`$ with $`\mathrm{gr}_Y(i)\le \mathrm{gr}_Y(k)`$ and with at least one of $`i,k`$ a string index, $`M_V(g)_{ik}=1_{ik}`$.

## Proof

The entrywise criterion for $`B_Y`$ constrains only string columns $`k`$ of nonnegative grade, which gives the reverse implication. For the forward implication, every remaining pair has $`i`$ a string index with $`\mathrm{gr}_Y(i)\le\mathrm{gr}_Y(k)\le0`$; the criterion for $`g^{-1}\in B_Y`$ applies at $`(\mathrm{rev}_Y(k),\mathrm{rev}_Y(i))`$ because string reversal negates grades. Write $`A^{\#}`$ for the [form adjoint](grh_form_adjoint_apply.md) of an adelic $`I\times I`$ matrix $`A`$ with respect to $`V`$ on both sides. Since $`M_V(g)-1=(M_V(g^{-1})-1)^{\#}`$ and the graded formula for the form adjoint expresses $`(A^{\#})_{ik}`$ as $`\overline{A_{\mathrm{rev}_Y(k),\mathrm{rev}_Y(i)}}`$ times scalars, this gives $`M_V(g)_{ik}=1_{ik}`$.

## Formalization

[Pinned Lean declaration](https://github.com/lsernau/grh-lean/blob/72fead102f663d5c7a407964a13dc0cf9d977207/grh-compact/src/Lib/Weil/Periods/FiniteBesselGroup.lean#L96-L102)

```lean
lemma Grading.mem_besselGroup_iff : g ∈ Y₁.besselGroup ↔ ∀ i k, Y₁.gradeOf i ≤ Y₁.gradeOf k →
  (Y₁.indexEquiv.symm i).isRight ∨ (Y₁.indexEquiv.symm
  k).isRight → V.ratCoordMatrix g i k = (1 : Matrix ..) i k := ⟨(by grind [inv_mem ·, congrFun₂ (by
  simpa using V.formAdjoint_ratCoordMatrix_mul V g⁻¹ 1 : V.formAdjoint V (_ - 1) = _ - 1) · ·,
  stringReversal, formAdjoint_apply, star_zero,
  gradeOf_stringReversal, Matrix.sub_apply, ← Y₁.mem_besselGroup_iff_sub_one.1]), by simp_all
  [mem_besselGroup_iff_sub_one, reindex_equiv Y₁.indexEquiv]⟩
```
