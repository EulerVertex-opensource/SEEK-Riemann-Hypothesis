---
type: lemma
title: "Agreement with the string map characterizes the left Bessel subgroup"
status: draft
source:
  kind: note
depends_on: [grh_mem_bessel_group_iff_sub_one, grh_exists_grade_of_succ_is_unit_string_map, grh_has_degree_ge_zero_of_mem_bessel_group, grh_has_degree_ge_zero_mul_string_map_mul_sub]
uses_definitions: [grh_bessel_group, grh_agrees_with_t, grh_rat_coord_matrix, grh_grade_of, grh_space_2, grh_std_form_2, grh_grading_2, grh_string_map]
tags: [lean, lean-source-deps, grh-lean, native]
formal:
  system: lean4
  decl: "Grading.agreesWithT_mul_iff"
  module: "Lib.Weil.Periods.UnfoldingStep"
  repo: "https://github.com/lsernau/grh-lean"
  rev: "72fead102f663d5c7a407964a13dc0cf9d977207"
  file: "Lib/Weil/Periods/UnfoldingStep.lean"
  lines: "72-79"
  statement_hash: "6bbaecb601c6"
  proof_hash: "96bce914125d"
---

## Statement

Let $`E`$ be a CM number field with a chosen complex embedding inducing each infinite place. Write $`\mathbb A_E=(\prod_{v\mid\infty}\mathbb C)\times\mathbb A_{E,f}`$ and use the resulting diagonal embedding $`E\to\mathbb A_E`$. Let $`\iota,\iota',X,X'`$ be finite index sets, let $`\varepsilon\colon\iota\to\{\pm1\}`$ and $`\varepsilon'\colon\iota'\to\{\pm1\}`$ be sign vectors, let $`N\in E`$, and let $`s\in\mathbb N`$. Put $`r=\max(s-1,0)`$.

Let $`V`$ and $`V'`$ be [spaces with points](../definitions/grh_space_2.md) for the respective sign vectors. Thus $`V=(J,x)`$ consists of a matrix $`J`$ over $`E`$ and an invertible adelic matrix $`x`$ satisfying $`x^*J_{\mathbb A}x=J_{\varepsilon,\mathbb A}`$, where $`J_{\mathbb A}`$ is the entrywise adelic image of $`J`$ and the [standard form](../definitions/grh_std_form_2.md) $`J_{\varepsilon,\mathbb A}`$ is $`\mathrm{diag}(\varepsilon)`$ at each infinite place and the identity over the finite adeles. Use the corresponding primed notation for $`V'`$. Here $`*`$ denotes conjugate transpose for the adelic involution. Let $`G_\varepsilon`$ and $`G_{\varepsilon'}`$ be the groups of invertible adelic matrices preserving the respective standard forms, and write $`M_V(g)=xgx^{-1}`$ and $`M_{V'}(g')=x'g'(x')^{-1}`$ for their [matrices in rational coordinates](../definitions/grh_rat_coord_matrix.md).

Let $`Y`$ be a [grading](../definitions/grh_grading_2.md) of $`V`$ with parameters $`(N,X,s)`$, and $`Y'`$ a grading of $`V'`$ with parameters $`(N,X',r)`$. A grading with string length $`m`$ gives a bijection from the disjoint union of its auxiliary index set and $`\{0,\ldots,m-1\}`$ to the matrix index set. In that indexing its Gram matrix is the identity on the auxiliary block and has zero cross blocks. On the string block the entry at $`(j,k)`$ is zero unless $`j+k=m-1`$, and is $`1`$ on that antidiagonal except that it is $`-N`$ when $`j=k`$. The grading also requires $`N`$ to be nonzero and fixed by CM conjugation and supplies a nonzero constant $`c`$ fixed by that conjugation. The grade is zero on auxiliary indices and is the integer $`m-1-2j`$ on string index $`j`$. Write $`\mathrm{gr}_Y`$ and $`\mathrm{gr}_{Y'}`$ for the [grade functions](../definitions/grh_grade_of.md) of $`Y`$ and $`Y'`$, respectively.

Write $`\mathsf T=\mathsf T_{Y,Y'}\in\mathrm{Mat}_{\iota'\times\iota}(\mathbb A_E)`$ for the [string map](../definitions/grh_string_map.md). Its entries are zero except possibly between target and source string indices of the same position $`j`$. At each such position the entry is the adelic image of the product of two factors. The first factor is $`1`$ if the equivalence “$`s`$ is odd if and only if $`2j+1< s`$” holds, and is the constant $`c`$ of $`Y`$ otherwise. The second factor is $`-N`$ if $`2j+1=s`$, and $`1`$ otherwise. A matrix $`M`$ [agrees](../definitions/grh_agrees_with_t.md) with $`\mathsf T`$ above positive grades if $`M_{ba}=\mathsf T_{ba}`$ for every $`b\in\iota'`$ and $`a\in\iota`$ with $`\mathrm{gr}_Y(a)>0`$ and $`\mathrm{gr}_{Y'}(b)<\mathrm{gr}_Y(a)`$; we say briefly that $`M`$ agrees with $`\mathsf T`$.

Write $`B_Y`$ and $`B_{Y'}`$ for the [Bessel subgroups](../definitions/grh_bessel_group.md) of the respective standard-form groups. For $`B_Y`$, membership means that $`(M_V(g)-I)_{ik}=0`$ for each column $`k`$ that is a string index of nonnegative grade and each row $`i`$ with $`\mathrm{gr}_Y(i)\le\mathrm{gr}_Y(k)`$. Use the corresponding primed condition for $`B_{Y'}`$. Let $`w\in\mathrm{Mat}_{\iota'\times\iota}(\mathbb A_E)`$ and $`\gamma\in G_\varepsilon`$. If $`\gamma\in B_Y`$ and $`w`$ agrees with $`\mathsf T`$, then for every $`\delta\in G_{\varepsilon'}`$, the matrix $`M_{V'}(\delta)\bigl(wM_V(\gamma)\bigr)`$ agrees with $`\mathsf T`$ if and only if $`\delta\in B_{Y'}`$.

## Proof

Put $`C=M_V(\gamma)`$ and $`D=w-\mathsf T`$. Since [Bessel subgroup elements have degree at least zero in rational coordinates](grh_has_degree_ge_zero_of_mem_bessel_group.md), $`C_{ja}=0`$ whenever $`\mathrm{gr}_Y(j)<\mathrm{gr}_Y(a)`$. For $`a\in\iota`$ and $`k\in\iota'`$ with $`\mathrm{gr}_Y(a)>0`$ and $`\mathrm{gr}_{Y'}(k)<\mathrm{gr}_Y(a)`$, expand $`(DC)_{ka}=\sum_{j\in\iota}D_{kj}C_{ja}`$. Terms with $`\mathrm{gr}_Y(j)<\mathrm{gr}_Y(a)`$ vanish by the condition on $`C`$. In every remaining term, $`\mathrm{gr}_Y(j)\ge\mathrm{gr}_Y(a)>0`$ and $`\mathrm{gr}_{Y'}(k)<\mathrm{gr}_Y(j)`$, so $`D_{kj}=0`$ by the hypothesis on $`w`$. Thus $`(DC)_{ka}=0`$ at all such entries.

Suppose $`\delta\in B_{Y'}`$ and put $`A=M_{V'}(\delta)`$. The same degree result for $`Y'`$ gives $`A_{bk}=0`$ whenever $`\mathrm{gr}_{Y'}(b)<\mathrm{gr}_{Y'}(k)`$. Fix $`b,a`$ with $`\mathrm{gr}_Y(a)>0`$ and $`\mathrm{gr}_{Y'}(b)<\mathrm{gr}_Y(a)`$. In the sum for $`(A(DC))_{ba}`$, the terms with $`\mathrm{gr}_{Y'}(k)>\mathrm{gr}_{Y'}(b)`$ vanish by the condition on $`A`$. In every remaining term, $`\mathrm{gr}_{Y'}(k)\le\mathrm{gr}_{Y'}(b)<\mathrm{gr}_Y(a)`$, so $`(DC)_{ka}=0`$ by the preceding calculation. Also, [the change in the string map under the two Bessel group actions has degree at least zero](grh_has_degree_ge_zero_mul_string_map_mul_sub.md); applied to $`\gamma`$ and $`\delta`$, this gives $`(A(\mathsf TC)-\mathsf T)_{ba}=0`$ whenever $`\mathrm{gr}_{Y'}(b)<\mathrm{gr}_Y(a)`$. Since

```math
A(wC)-\mathsf T=A(DC)+(A(\mathsf TC)-\mathsf T),
```

the matrix $`A(wC)`$ agrees with $`\mathsf T`$.

For the converse, set $`W=wC`$. Applying the direction just proved to the identity element of $`B_{Y'}`$ shows that $`W`$ agrees with $`\mathsf T`$, since $`M_{V'}`$ sends the group identity to $`I`$. Now let $`\delta\in G_{\varepsilon'}`$ and suppose $`AW`$ agrees with $`\mathsf T`$, where $`A=M_{V'}(\delta)`$. Subtracting the two agreement equalities gives

```math
\bigl((A-I)W\bigr)_{ba}=0
\qquad\text{if }\mathrm{gr}_Y(a)>0\text{ and }\mathrm{gr}_{Y'}(b)<\mathrm{gr}_Y(a).
```

Fix $`b\in\iota'`$ and put $`m_l=(A-I)_{bl}`$ for $`l\in\iota'`$. We prove that $`m_k=0`$ whenever $`k`$ is a string index with $`\mathrm{gr}_{Y'}(k)\ge0`$ and $`\mathrm{gr}_{Y'}(b)\le\mathrm{gr}_{Y'}(k)`$. Use strong induction on an integer weight over a finite set on $`\iota'`$ with weight $`-\mathrm{gr}_{Y'}`$. For an index $`k`$ satisfying the two conditions, take any $`l`$ with $`\mathrm{gr}_{Y'}(l)>\mathrm{gr}_{Y'}(k)`$. Then $`\mathrm{gr}_{Y'}(l)>0`$, so $`l`$ is a string index because auxiliary indices have grade zero. Also $`\mathrm{gr}_{Y'}(l)>\mathrm{gr}_{Y'}(k)\ge\mathrm{gr}_{Y'}(b)`$. The induction hypothesis therefore gives $`m_l=0`$. This proves that $`m`$ vanishes at every grade strictly above $`\mathrm{gr}_{Y'}(k)`$.

Apply [the existence of a unit string-map entry one grade higher](grh_exists_grade_of_succ_is_unit_string_map.md) to $`k`$. It gives $`a\in\iota`$ with $`\mathrm{gr}_Y(a)=\mathrm{gr}_{Y'}(k)+1`$ and a unit $`\mathsf T_{ka}`$ such that, for a matrix agreeing with $`\mathsf T`$ and a row vanishing above grade $`\mathrm{gr}_{Y'}(k)`$, the row's dot product with column $`a`$ is its entry at $`k`$ times $`\mathsf T_{ka}`$. Applying this to $`W`$ and $`m`$ yields

```math
\sum_{l\in\iota'}m_lW_{la}=m_k\mathsf T_{ka}.
```

Since $`\mathrm{gr}_Y(a)=\mathrm{gr}_{Y'}(k)+1>0`$ and $`\mathrm{gr}_{Y'}(b)\le\mathrm{gr}_{Y'}(k)<\mathrm{gr}_Y(a)`$, the sum on the left is the vanishing entry $`\bigl((A-I)W\bigr)_{ba}`$. Multiplying by the inverse of $`\mathsf T_{ka}`$ gives $`m_k=0`$ and completes the induction. The row $`b`$ was arbitrary, so the [entrywise criterion for membership in the Bessel subgroup](grh_mem_bessel_group_iff_sub_one.md) gives $`\delta\in B_{Y'}`$.

## Formalization

[Pinned Lean declaration](https://github.com/lsernau/grh-lean/blob/72fead102f663d5c7a407964a13dc0cf9d977207/grh-compact/src/Lib/Weil/Periods/UnfoldingStep.lean#L72-L79)

```lean
lemma Grading.agreesWithT_mul_iff {w γ} (hγ : γ ∈ Y.besselGroup) (hw : Y.AgreesWithT Y' w) : ∀ δ,
  Y.AgreesWithT Y' (V'.ratCoordMatrix δ * (w * V.ratCoordMatrix γ)) ↔
  δ ∈ Y'.besselGroup := suffices ∀ {δ}, _ from (⟨fun h ↦ Y'.mem_besselGroup_iff_sub_one.2 fun b ↦
    int_weight_induction (-Y'.gradeOf ·) fun k o p _ ↦ (Y.exists_gradeOf_succ_isUnit_stringMap _ k
    p).elim fun a ⟨_, t, e⟩ ↦ by rw [← t.mul_left_eq_zero, ← e (this (one_mem
    _)), ← mul_apply'] <;> simp <;> grind [by simpa using this (one_mem _) b a], @this ·⟩)
  by grind [→ hasDegreeGe_zero_of_mem_besselGroup, → hasDegreeGe_zero_mul_stringMap_mul_sub,
    Matrix.mul_apply, -sum_eq_zero]
```
