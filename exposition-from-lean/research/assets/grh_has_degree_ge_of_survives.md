---
type: lemma
title: "The survival condition forces the difference from the string map to have nonnegative degree"
status: draft
source:
  kind: note
depends_on: [grh_exists_grade_of_succ_is_unit_string_map, grh_form_adjoint_apply, grh_eq_of_survives]
uses_definitions: [grh_agrees_with_t, grh_survives, grh_grade_of, grh_string_map, grh_string_reversal, grh_weil_data, grh_space_2, grh_grading_2, grh_unipotent, grh_rat_coord_matrix, grh_hom_bicharacter]
tags: [lean, lean-source-deps, grh-lean, native]
formal:
  system: lean4
  decl: "Grading.hasDegreeGe_of_survives"
  module: "Lib.Weil.Periods.UnfoldingStep"
  repo: "https://github.com/lsernau/grh-lean"
  rev: "72fead102f663d5c7a407964a13dc0cf9d977207"
  file: "Lib/Weil/Periods/UnfoldingStep.lean"
  lines: "81-87"
  statement_hash: "81a846ba7a22"
  proof_hash: "71ef18820b75"
---

## Statement

Let $`E`$ be a CM number field with a chosen complex embedding at each infinite place inducing that place. Write $`\mathbb A_E`$ for its adele ring and equip $`E`$ with the specified [Weil datum](../definitions/grh_weil_data.md) $`\mathcal W_E`$. Let $`\iota,\iota',X,X'`$ be finite sets, let $`s\in\mathbb N`$, and let $`\varepsilon\colon\iota\to\mathbb Z^\times`$ and $`\varepsilon'\colon\iota'\to\mathbb Z^\times`$. Fix $`N\in E`$, [spaces](../definitions/grh_space_2.md) $`V`$ over $`E`$ with index set $`\iota`$ and signs $`\varepsilon`$ and $`V'`$ with index set $`\iota'`$ and signs $`\varepsilon'`$, and [gradings](../definitions/grh_grading_2.md) $`Y`$ of $`V`$ with parameters $`(N,X,s)`$ and $`Y'`$ of $`V'`$ with parameters $`(N,X',s')`$, where $`s'=\max(s-1,0)`$. Here a space has a Gram matrix $`J`$ over $`E`$ and an adelic point $`x`$ with $`x^*J_{\mathbb A}x`$ equal to the diagonal sign matrix at infinity and the identity at the finite places. A grading of length $`r`$ identifies its basis indices with the disjoint union of its complementary indices and $`\{0,\ldots,r-1\}`$. Its Gram matrix is block diagonal, with the identity on the complement and a string block pairing position $`h`$ with position $`r-1-h`$ with coefficient $`1`$, or $`-N`$ if the two positions coincide. The grading requires $`N`$ to be nonzero and fixed by conjugation and carries a nonzero conjugation-fixed scalar $`c`$.

Write $`\mathrm{gr}_Y`$ and $`\mathrm{gr}_{Y'}`$ for the [grades](../definitions/grh_grade_of.md), with grade zero on the complementary indices and integer grade $`r-1-2h`$ at string position $`h`$ in a grading of length $`r`$. Let $`\mathsf T=\mathsf T_{Y,Y'}\in\mathrm{Mat}_{\iota'\times\iota}(\mathbb A_E)`$ be the [string map](../definitions/grh_string_map.md). Its entries vanish outside pairs of source and target string indices at the same position $`h`$. At such a pair the entry is the diagonal adelic image of the product of two factors. The first factor is $`1`$ if $`s`$ is odd exactly when $`2h+1< s`$, and the scalar $`c_Y`$ of $`Y`$ otherwise. The second factor is $`-N`$ if $`2h+1=s`$, and $`1`$ otherwise.

Let $`w\in\mathrm{Mat}_{\iota'\times\iota}(\mathbb A_E)`$. Assume $`w_{ba}=\mathsf T_{ba}`$ whenever $`0<\mathrm{gr}_Y(a)`$ and $`\mathrm{gr}_{Y'}(b)<\mathrm{gr}_Y(a)`$. Assume also that for every $`u`$ in the [unipotent subgroup](../definitions/grh_unipotent.md) $`N_Y`$, if its [matrix in rational coordinates](../definitions/grh_rat_coord_matrix.md) $`U=M_V(u)`$ is such that $`U-I`$ has degree at least $`2`$ for the weights $`(\mathrm{gr}_Y,\mathrm{gr}_Y)`$ and $`w(U-I)`$ has degree at least $`1`$ for the weights $`(\mathrm{gr}_{Y'},\mathrm{gr}_Y)`$, then $`\beta_{V,V'}(\mathsf TU,\mathsf T)=\beta_{V,V'}(wU,w)`$, where $`\beta_{V,V'}`$ is the [Hom-space bicharacter](../definitions/grh_hom_bicharacter.md). Here a matrix $`M`$ has degree at least $`k`$ for the weights $`(d_{\mathrm{out}},d_{\mathrm{in}})`$ if $`M_{ba}=0`$ whenever $`d_{\mathrm{out}}(b)< d_{\mathrm{in}}(a)+k`$.

Then $`w-\mathsf T`$ has degree at least $`0`$ for the weights $`(\mathrm{gr}_{Y'},\mathrm{gr}_Y)`$. Equivalently, for every $`b\in\iota'`$ and $`a\in\iota`$ with $`\mathrm{gr}_{Y'}(b)<\mathrm{gr}_Y(a)`$, one has $`w_{ba}=\mathsf T_{ba}`$.

## Proof

Write $`\mathrm{rev}_Y`$ and $`\mathrm{rev}_{Y'}`$ for the two [string reversals](../definitions/grh_string_reversal.md). Each fixes the complementary indices and sends a string position $`h`$ to $`r-1-h`$ in a string of length $`r`$. In particular, each is an involution and negates the grade. For a matrix $`M`$ between the two spaces, write $`M^{\#}`$ for its form adjoint in the reverse direction. By the [entrywise formula for the form adjoint in graded coordinates](grh_form_adjoint_apply.md), the entry $`(M^{\#})_{k l}`$ for $`M\colon V\to V'`$ is a scalar multiple of $`\overline{M_{\mathrm{rev}_{Y'}(l),\mathrm{rev}_Y(k)}}`$, with factors from the two Gram matrices as specified by that formula. Thus a zero entry at $`(\mathrm{rev}_{Y'}(l),\mathrm{rev}_Y(k))`$ gives a zero adjoint entry at $`(k,l)`$. The formula also applies with the two spaces interchanged.

A nonzero entry $`\mathsf T_{pa}`$ requires $`\mathrm{gr}_{Y'}(p)=\mathrm{gr}_Y(a)-1`$. Indeed, the two indices must be at the same string position, so the target string is nonempty. In that case $`s'=s-1`$, and subtracting the integer grades at that position gives $`-1`$.

Apply strong induction on an integer weight to the target index $`b`$, taking the induction assertion to be agreement with $`\mathsf T`$ in row $`b`$ at every column of grade strictly above $`\mathrm{gr}_{Y'}(b)`$. Fix $`a`$ with $`\mathrm{gr}_{Y'}(b)<\mathrm{gr}_Y(a)`$ and suppose the assertion holds in all rows of grade strictly below $`\mathrm{gr}_{Y'}(b)`$. If $`\mathrm{gr}_Y(a)>0`$, the agreement hypothesis gives the result. Hence suppose $`\mathrm{gr}_Y(a)\le 0`$. For every $`p`$ with $`\mathrm{gr}_{Y'}(p)<\mathrm{gr}_{Y'}(b)`$ the induction hypothesis applies at $`(p,a)`$. Since the grades are integers, $`\mathrm{gr}_{Y'}(p)<\mathrm{gr}_{Y'}(b)\le \mathrm{gr}_Y(a)-1`$, and the support condition for $`\mathsf T`$ therefore gives

```math
w_{pa}=\mathsf T_{pa}=0 \qquad\text{whenever }\mathrm{gr}_{Y'}(p)<\mathrm{gr}_{Y'}(b).
```

Put $`r=\mathrm{rev}_{Y'}(b)`$ and $`k=\mathrm{rev}_Y(a)`$. Then $`\mathrm{gr}_{Y'}(r)=-\mathrm{gr}_{Y'}(b)\ge 1`$ and $`\mathrm{gr}_Y(k)=-\mathrm{gr}_Y(a)\ge 0`$. The grade bound on $`r`$ meets the hypothesis of [the existence of a unit string-map entry one grade higher](grh_exists_grade_of_succ_is_unit_string_map.md), whose threshold is zero on the string and one on the complement. It supplies a source index $`i`$ with $`\mathrm{gr}_Y(i)=\mathrm{gr}_{Y'}(r)+1`$, a unit $`t=\mathsf T_{ri}`$ in $`\mathbb A_E`$, and the following column identity. For any matrix $`B`$ satisfying the agreement hypothesis and any target vector $`m`$ vanishing at all $`l`$ with $`\mathrm{gr}_{Y'}(l)>\mathrm{gr}_{Y'}(r)`$, one has

```math
\sum_{l\in\iota'}m_l B_{li}=m_r t.
```

This applies both to $`B=w`$ and to $`B=\mathsf T`$, since $`\mathsf T`$ agrees with itself.

Use the source coordinate vector $`e_i`$ and index $`k`$ in [the coordinate equality forced by survival](grh_eq_of_survives.md), with target weights $`\mathrm{gr}_{Y'}`$. Its first condition holds since $`\mathrm{gr}_Y(i)=-\mathrm{gr}_{Y'}(b)+1\ge -\mathrm{gr}_Y(a)+2=\mathrm{gr}_Y(k)+2`$ and $`\mathrm{gr}_Y(k)\ge0`$. For its second condition, take $`p`$ with $`\mathrm{gr}_{Y'}(p)\le\max(\mathrm{gr}_Y(k),-1)=\mathrm{gr}_Y(k)`$. Then $`\mathrm{gr}_{Y'}(p)<\mathrm{gr}_{Y'}(r)`$, so the target coordinate vector at $`p`$ is supported in grades at most $`\mathrm{gr}_{Y'}(r)`$. The column identity with this vector gives $`w_{pi}=0`$, since $`p\ne r`$. Thus $`(we_i)_p=0`$ throughout the required range. For its third condition, let $`p,q`$ satisfy $`\mathrm{gr}_{Y'}(p)+\mathrm{gr}_Y(q)\le0`$. If $`q\ne i`$, then $`(e_i)_q=0`$. If $`q=i`$, then $`\mathrm{gr}_{Y'}(p)\le-\mathrm{gr}_Y(i)=\mathrm{gr}_{Y'}(b)-1`$, and the induction step already gives $`w_{pa}=0`$. Here $`a=\mathrm{rev}_Y(k)`$, so this is precisely the other permitted vanishing in the third condition. The survival hypothesis now gives

```math
(\mathsf T^{\#}\mathsf T)_{ki}=(w^{\#}w)_{ki}.
```

For either $`B=\mathsf T`$ or $`B=w`$, the vector $`m_l=(B^{\#})_{kl}`$ vanishes when $`\mathrm{gr}_{Y'}(l)>\mathrm{gr}_{Y'}(r)`$. In fact, $`\mathrm{gr}_{Y'}(\mathrm{rev}_{Y'}(l))=-\mathrm{gr}_{Y'}(l)<-\mathrm{gr}_{Y'}(r)=\mathrm{gr}_{Y'}(b)`$, so $`B_{\mathrm{rev}_{Y'}(l),a}=0`$ by the lower-row vanishing above. The adjoint entry formula gives the asserted vanishing of $`m_l`$. Applying the column identity to this vector therefore yields $`(B^{\#}B)_{ki}=(B^{\#})_{kr}t`$. Cancel the unit $`t`$ in the displayed equality to obtain $`(\mathsf T^{\#})_{kr}=(w^{\#})_{kr}`$.

Finally, the adjoint entry formula in the reverse direction expresses the $`(b,a)`$ entry of each double adjoint using the conjugate of its $`(\mathrm{rev}_Y(a),\mathrm{rev}_{Y'}(b))=(k,r)`$ entry in the first adjoint, with the same Gram factors for both matrices. The double adjoints therefore agree at $`(b,a)`$. Since taking the form adjoint twice recovers the original matrix, these entries are $`\mathsf T_{ba}`$ and $`w_{ba}`$. This closes the induction and proves the degree bound.

## Formalization

[Pinned Lean declaration](https://github.com/lsernau/grh-lean/blob/72fead102f663d5c7a407964a13dc0cf9d977207/grh-compact/src/Lib/Weil/Periods/UnfoldingStep.lean#L81-L87)

```lean
lemma Grading.hasDegreeGe_of_survives {w} (hw : Y.AgreesWithT Y' w) (H : Y.Survives Y' Y'.gradeOf
  w) : HasDegreeGe Y'.gradeOf Y.gradeOf 0 (w - Y.stringMap Y') := int_weight_induction Y'.gradeOf
  fun b m a l ↦ sub_eq_zero.2 (by_contra (· ((Y.exists_gradeOf_succ_isUnit_stringMap Y'
  (Y'.stringReversal b) (by grind)).elim fun i ⟨n, t, e⟩ ↦ by rw [← V.formAdjoint_formAdjoint _ w,
  Y'.formAdjoint_apply Y, ← (by simpa (disch := grind [Y.formAdjoint_apply Y']) [mul_apply', e,
  t.mul_left_inj] using Y.eq_of_survives _ H (Pi.single i 1) (Y.stringReversal a) :),
  ← formAdjoint_apply, formAdjoint_formAdjoint])))
```
