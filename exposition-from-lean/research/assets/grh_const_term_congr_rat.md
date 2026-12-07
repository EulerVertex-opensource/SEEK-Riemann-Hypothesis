---
type: lemma
title: "Constant-term invariance on rational cosets modulo nonnegative-degree maps"
status: draft
source:
  kind: note
depends_on: [grh_space_theta_u3f1, grh_theta_eq_raw_theta, grh_is_theta_functional_raw_theta, grh_vec_at_point_hom, grh_hom_bicharacter_eq, grh_form_adjoint_apply, grh_grade_of_string_reversal]
uses_definitions: [grh_nonneg_maps, grh_grading_const_term, grh_mat_to_vec, grh_vec_to_mat, grh_weil_data, grh_space_2, grh_grading_2, grh_space_hom, grh_string_reversal, grh_grade_of, grh_hom_at_point, grh_quot_mean, grh_raw_theta, grh_vec_at_point]
tags: [lean, lean-source-deps, grh-lean, native]
formal:
  system: lean4
  decl: "Grading.constTerm_congr_rat"
  module: "Lib.Weil.Periods.UnfoldingStep"
  repo: "https://github.com/lsernau/grh-lean"
  rev: "72fead102f663d5c7a407964a13dc0cf9d977207"
  file: "Lib/Weil/Periods/UnfoldingStep.lean"
  lines: "176-182"
  statement_hash: "83756e886312"
  proof_hash: "b60a3251136e"
---

## Statement

Let $`E`$ be a CM number field with a chosen complex embedding inducing each infinite place and with a [Weil datum](../definitions/grh_weil_data.md) $`\mathcal W_E`$. Let $`\iota,\iota',X,X'`$ be finite index sets, let $`s\in\mathbb N`$ and $`N\in E`$, and let $`\varepsilon:\iota\to\mathbb Z^\times`$ and $`\varepsilon':\iota'\to\mathbb Z^\times`$ be sign functions. Take framed hermitian [spaces](../definitions/grh_space_2.md) $`V`$ and $`V'`$ with these respective index sets and signs, a [grading](../definitions/grh_grading_2.md) $`Y`$ of $`V`$ with parameters $`(N,X,s)`$, an integer weight function $`d:\iota'\to\mathbb Z`$, a vector $`f\in\mathcal S(\mathrm{Hom}(V,V'))`$ in the Weil model of the [Hom space](../definitions/grh_space_hom.md), and a grading $`Y'`$ of $`V'`$ with parameters $`(N,X',\max(s-1,0))`$. Assume that $`d(\mathrm{rev}_{Y'}(b))=-d(b)`$ for every $`b\in\iota'`$, where $`\mathrm{rev}_{Y'}`$ is the [string reversal](../definitions/grh_string_reversal.md) of $`Y'`$.

Let $`\mathrm{Mat}_{\iota'\times\iota}(E)`$ be the additive subgroup of rational adelic matrices of $`\mathrm{Mat}_{\iota'\times\iota}(\mathbb A_E)`$, obtained by embedding matrices over $`E`$ diagonally, entry by entry. Let $`\mathcal M^{\ge0}_{Y,d}`$ be the [subgroup of rational matrices of nonnegative degree](../definitions/grh_nonneg_maps.md), consisting of the $`w\in\mathrm{Mat}_{\iota'\times\iota}(E)`$ with $`w_{ba}=0`$ whenever $`d(b)<\mathrm{gr}_Y(a)`$, where $`\mathrm{gr}_Y`$ is the [grade](../definitions/grh_grade_of.md) of $`Y`$. Write $`C_{Y,d}`$ for the [constant term along maps of positive degree](../definitions/grh_grading_const_term.md). For every $`w,w'\in\mathrm{Mat}_{\iota'\times\iota}(E)`$ with the same class in $`\mathrm{Mat}_{\iota'\times\iota}(E)/\mathcal M^{\ge0}_{Y,d}`$,

```math
C_{Y,d}(f;w)=C_{Y,d}(f;w').
```

## Proof

Write $`U=\mathrm{Hom}(V,V')`$ and let $`\mathrm{vec}_{V,V'}`$ be the [frame coordinates of a homomorphism](../definitions/grh_hom_at_point.md). Thus $`\mathrm{vec}_{V,V'}`$ sends a matrix $`m`$ in rational coordinates to the vector of entries of $`x_{V'}^{-1}m x_V`$. For an adelic vector $`u`$ indexed by $`\iota'\times\iota`$, let $`p(u)`$ be the matrix whose $`(b,a)`$ entry is $`u(b,a)`$ if $`d(b)>\mathrm{gr}_Y(a)`$ and zero otherwise. By the definitions of the constant term and of the [Haar mean over chosen coset representatives](../definitions/grh_quot_mean.md), the constant term at $`w`$ is the Haar probability integral over the additive quotient of the adelic vectors by the coordinatewise diagonal image of $`E^{\iota'\times\iota}`$. At the chosen representative $`u`$ of a quotient class, its integrand is $`(\varrho(\mathrm{vec}_{V,V'}(w))f)(\mathrm{vec}_{V,V'}(p(u)))`$, with $`\varrho`$ the Heisenberg operators of $`U`$. We compare the integrands at the same representative.

Let $`\theta^{\mathrm{raw}}_U`$ be the [raw theta functional](../definitions/grh_raw_theta.md) of $`U`$ and let $`\beta`$ be the Heisenberg bicharacter of $`U`$. By [adelic evaluation by the theta functional](grh_space_theta_u3f1.md) and [the equality of the theta functional and the raw theta functional](grh_theta_eq_raw_theta.md), the integrand at $`w`$ is $`\theta^{\mathrm{raw}}_U(\varrho(\mathrm{vec}_{V,V'}(p(u)))\varrho(\mathrm{vec}_{V,V'}(w))f)`$. Since $`w`$ is the diagonal image of a matrix over $`E`$, [the adelic coordinates of a rational matrix in the Hom space](grh_vec_at_point_hom.md) identify $`\mathrm{vec}_{V,V'}(w)`$ with the image under the [adelic coordinates](../definitions/grh_vec_at_point.md) $`y\mapsto x_U^{-1}y`$ of that matrix read as a vector. Thus $`\mathrm{vec}_{V,V'}(w)\in R_U`$, the group of rational vectors of $`U`$. The same holds for $`w'`$. Commuting the two operators by the commutation law for adelic Heisenberg operators, taking the scalar through the complex-linear functional, and applying the rational invariance of [the raw theta functional](grh_is_theta_functional_raw_theta.md) gives

```math
\theta^{\mathrm{raw}}_U(\varrho(\mathrm{vec}_{V,V'}(p(u)))\varrho(\mathrm{vec}_{V,V'}(w))f)
=\beta(\mathrm{vec}_{V,V'}(p(u)),\mathrm{vec}_{V,V'}(w))^2\,\theta^{\mathrm{raw}}_U(\varrho(\mathrm{vec}_{V,V'}(p(u)))f).
```

The corresponding formula for $`w'`$ has the same last factor.

Set $`D=w-w'`$. The equality of quotient classes gives $`D\in\mathcal M^{\ge0}_{Y,d}`$. Write $`\mathrm{rev}_Y`$ for the string reversal of $`Y`$. For any matrix $`m`$, write $`m^{\#}`$ for its form adjoint with respect to $`V`$ and $`V'`$. By the [entrywise formula for the form adjoint in graded coordinates](grh_form_adjoint_apply.md), the entry $`(m^{\#})_{ab}`$ is the conjugate of $`m_{\mathrm{rev}_{Y'}(b),\mathrm{rev}_Y(a)}`$ multiplied by the two embedded graded Gram entries. If $`d(b)>\mathrm{gr}_Y(a)`$, then the hypothesis on $`d`$ and the fact that [string reversal negates the grade](grh_grade_of_string_reversal.md) give $`d(\mathrm{rev}_{Y'}(b))=-d(b)<-\mathrm{gr}_Y(a)=\mathrm{gr}_Y(\mathrm{rev}_Y(a))`$. Hence $`D_{\mathrm{rev}_{Y'}(b),\mathrm{rev}_Y(a)}=0`$ and $`(D^{\#})_{ab}=0`$. If $`d(b)\le \mathrm{gr}_Y(a)`$, then $`p(u)_{ba}=0`$. Every summand in the trace therefore vanishes:

```math
\mathrm{tr}(D^{\#} p(u))
=\sum_{a\in\iota}\sum_{b\in\iota'}(D^{\#})_{ab}p(u)_{ba}=0.
```

The adjoint preserves subtraction, since conjugate transpose does and the two Gram factors are fixed. Thus $`\mathrm{tr}(w^{\#} p(u))=\mathrm{tr}((w')^{\#} p(u))`$. By the [trace formula for the adelic Hom bicharacter](grh_hom_bicharacter_eq.md), $`\beta(\mathrm{vec}_{V,V'}(p(u)),\mathrm{vec}_{V,V'}(w))`$ is the standard adelic additive character evaluated at this first trace times the diagonal image of $`j/2`$ from the Weil datum. The phase for $`w'`$ has the same character argument. The two integrands are consequently equal at every chosen representative, and integrating gives the asserted equality.

## Formalization

[Pinned Lean declaration](https://github.com/lsernau/grh-lean/blob/72fead102f663d5c7a407964a13dc0cf9d977207/grh-compact/src/Lib/Weil/Periods/UnfoldingStep.lean#L176-L182)

```lean
lemma constTerm_congr_rat (w w' : ratMatrices E ι' ι) (e : (w : _ ⧸ Y.nonnegMaps d) = w') :
  Y.constTerm d f w = Y.constTerm d f w' := by
  obtain ⟨⟨_, w, rfl⟩, _, z, rfl⟩ := w, w'; delta constTerm; congr! 2
  iterate 2 erw [← θ_ϱ, ϱ_swap, map_smul, theta_eq_rawTheta,
    (isThetaFunctional_rawTheta _).1 _ ⟨matToVec _, vecAtPoint_hom ..⟩, eq_comm]
  simp_all [eq_iff_sub_mem, nonnegMaps, HasDegreeGe, ← map_sub, homBicharacter_eq, trace, mul_apply,
    Y.formAdjoint_apply Y', vecToMat, indicator]
```
