---
type: lemma
title: "Invariance of the constant term at the string map under rational Bessel translations"
status: draft
source:
  kind: note
depends_on: [grh_const_term_mul, grh_grade_of_string_reversal, grh_has_degree_ge_zero_of_mem_bessel_group, grh_const_term_congr_rat, grh_mul_mem_rat_matrices, grh_has_degree_ge_zero_mul_string_map_mul_sub]
uses_definitions: [grh_rat_bessel, grh_const_term_at_t, grh_space_2, grh_grading_2, grh_weil_data, grh_space_hom, grh_string_map, grh_grade_of, grh_twisted_pair_weil, grh_grading_const_term, grh_rat_coord_matrix, grh_string_reversal, grh_rat_parabolic, grh_nonneg_maps]
tags: [lean, lean-source-deps, grh-lean, native]
formal:
  system: lean4
  decl: "Grading.constTermAtT_rat_mul"
  module: "Lib.Weil.Periods.UnfoldingStep"
  repo: "https://github.com/lsernau/grh-lean"
  rev: "72fead102f663d5c7a407964a13dc0cf9d977207"
  file: "Lib/Weil/Periods/UnfoldingStep.lean"
  lines: "265-269"
  statement_hash: "8e22400ca850"
  proof_hash: "be425eb5a384"
---

## Statement

Let $`E`$ be a CM number field with a chosen complex embedding inducing each infinite place. Let $`\iota,\iota',X,X'`$ be finite index sets, let $`s\in\mathbb N`$ and $`N\in E`$, and let $`\varepsilon\colon\iota\to\mathbb Z^\times`$ and $`\varepsilon'\colon\iota'\to\mathbb Z^\times`$ be sign vectors. Take framed Hermitian [spaces](../definitions/grh_space_2.md) $`V`$ over $`E`$ with index set $`\iota`$ and signs $`\varepsilon`$ and $`V'`$ with index set $`\iota'`$ and signs $`\varepsilon'`$, and a [grading](../definitions/grh_grading_2.md) $`Y`$ of $`V`$ with parameters $`(N,X,s)`$. Equip $`E`$ with a [Weil datum](../definitions/grh_weil_data.md) $`\mathcal W_E`$. For each finite set $`n`$, let $`\alpha_n`$ be a continuous circle-valued character of the norm-one adelic group of $`E`$ that is trivial on its rational points, and put $`\mathbf a=(\alpha_n)_n`$. Take $`f\in\mathcal S(\mathrm{Hom}(V,V'))`$, the adelic Heisenberg model for the framed [Hom space](../definitions/grh_space_hom.md), and a grading $`Y'`$ of $`V'`$ with parameters $`(N,X',\max(s-1,0))`$.

Write $`G_\varepsilon=G(E,\varepsilon)`$ for the product of the complex unitary groups of $`\mathrm{diag}(\varepsilon)`$ over the infinite places and the finite adelic unitary group of the identity form. Define $`G_{\varepsilon'}`$ using $`\varepsilon'`$. The [rational Bessel subgroup](../definitions/grh_rat_bessel.md) $`B_Y(E)=\Gamma_V\cap B_Y`$ consists of the elements of the embedded rational unitary group $`\Gamma_V`$ whose matrix in rational coordinates agrees with the identity in each column of a string vector of nonnegative grade, at every row of grade at most that of the column. Define $`B_{Y'}(E)`$ using $`V'`$ and $`Y'`$.

Let $`\mathsf T=\mathsf T_{Y,Y'}`$ be the [string map](../definitions/grh_string_map.md) and $`d=\mathrm{gr}_{Y'}`$ the [grade](../definitions/grh_grade_of.md) of $`Y'`$. Write $`\omega_{\mathbf a}`$ for the [twisted pair Weil representation](../definitions/grh_twisted_pair_weil.md), and let $`C_{Y,d}(F;w)`$ be the [constant term along maps of positive degree](../definitions/grh_grading_const_term.md). This constant term is the quotient mean of the function obtained by evaluating the Heisenberg translate of $`F`$ by $`w`$ on the projection to entries $`(b,a)`$ with $`d(b)>\mathrm{gr}_Y(a)`$, using the Hom frame for both the translation and the evaluation. The mean integrates at the chosen representatives of adelic matrices modulo rational matrices with respect to Haar probability measure. Thus $`C^{\mathsf T}_{Y,Y'}(g,h)=C_{Y,d}(\omega_{\mathbf a}(g,h)f;\mathsf T)`$ is the [constant term at the string map](../definitions/grh_const_term_at_t.md).

For every $`\gamma\in B_Y(E)`$, $`\delta\in B_{Y'}(E)`$, $`g\in G_\varepsilon`$ and $`h\in G_{\varepsilon'}`$, in that order, one has

```math
C^{\mathsf T}_{Y,Y'}(\gamma g,\delta h)=C^{\mathsf T}_{Y,Y'}(g,h).
```

## Proof

Write $`M_V(k)=x_V k x_V^{-1}`$ for the [matrix in rational coordinates](../definitions/grh_rat_coord_matrix.md), and use $`M_{V'}`$ for the corresponding map for $`V'`$. Since [string reversal negates the grade](grh_grade_of_string_reversal.md), the target weight function $`d`$ satisfies $`d(\mathrm{rev}_{Y'}(b))=-d(b)`$ for every $`b\in\iota'`$, where $`\mathrm{rev}_{Y'}`$ is the [string reversal](../definitions/grh_string_reversal.md) of $`Y'`$. This supplies the weight symmetry required by both constant-term results below.

Since $`\delta\in B_{Y'}(E)`$, it belongs to both $`\Gamma_{V'}`$ and $`B_{Y'}`$. Since [Bessel subgroup elements have degree at least zero in rational coordinates](grh_has_degree_ge_zero_of_mem_bessel_group.md), the entry $`M_{V'}(\delta)_{ba}`$ vanishes whenever $`d(b)< d(a)`$. This is exactly the block upper triangular condition for the level function $`-d`$, since $`-d(b)>-d(a)`$ is equivalent to $`d(b)< d(a)`$. Together with $`\delta\in\Gamma_{V'}`$ this gives $`\delta\in P_{V',d}(E)`$, the [rational parabolic subgroup](../definitions/grh_rat_parabolic.md) of $`d`$. We may therefore apply the rational Bessel and rational parabolic case of [the transformation of the constant term under rational Bessel and parabolic elements](grh_const_term_mul.md) to $`\gamma,\delta`$ and $`w=\mathsf T`$. With $`F=\omega_{\mathbf a}(g,h)f`$ and $`W=M_{V'}(\delta^{-1})\mathsf T M_V(\gamma)`$, it gives

```math
C^{\mathsf T}_{Y,Y'}(\gamma g,\delta h)=C_{Y,d}(F;W).
```

The string map $`\mathsf T`$ is rational because its definition applies the diagonal embedding entrywise to a matrix over $`E`$. The rational Bessel subgroups are subgroups, so $`\delta^{-1}\in B_{Y'}(E)`$. In particular $`\delta^{-1}\in \Gamma_{V'}`$ and $`\gamma\in \Gamma_V`$. Since [multiplication by rational unitary points preserves rational adelic matrices](grh_mul_mem_rat_matrices.md), these two rational memberships and the rationality of $`\mathsf T`$ show that $`W`$ is rational.

Apply [the degree bound for the change in the string map under the two Bessel group actions](grh_has_degree_ge_zero_mul_string_map_mul_sub.md) to the Bessel memberships of $`\gamma`$ and $`\delta^{-1}`$. It gives that $`W-\mathsf T`$ has degree at least $`0`$ for the weights $`(d,\mathrm{gr}_Y)`$. In other words, the entry $`(W-\mathsf T)_{ba}`$ vanishes whenever $`d(b)<\mathrm{gr}_Y(a)`$. As $`W`$ and $`\mathsf T`$ are rational, their difference is therefore in the [additive subgroup of rational matrices of nonnegative degree](../definitions/grh_nonneg_maps.md) $`\mathcal M^{\ge0}_{Y,d}`$. Hence the classes of $`W`$ and $`\mathsf T`$ modulo that subgroup are equal. Using the weight symmetry already established, [the invariance of the constant term on rational cosets modulo nonnegative-degree maps](grh_const_term_congr_rat.md) gives $`C_{Y,d}(F;W)=C_{Y,d}(F;\mathsf T)`$. The latter is $`C^{\mathsf T}_{Y,Y'}(g,h)`$ by definition, which proves the equality.

## Formalization

[Pinned Lean declaration](https://github.com/lsernau/grh-lean/blob/72fead102f663d5c7a407964a13dc0cf9d977207/grh-compact/src/Lib/Weil/Periods/UnfoldingStep.lean#L265-L269)

```lean
lemma constTermAtT_rat_mul (γ : Y.ratBessel) (δ : Y'.ratBessel) g h : Y.constTermAtT Y' α f (γ * g)
  (δ * h) = Y.constTermAtT Y' α f g h := (constTerm_mul Y'.gradeOf_stringReversal (.inl ⟨γ.2, δ.2.1,
  (by simpa using hasDegreeGe_zero_of_mem_besselGroup _ δ.2.2 ·)⟩) ..).trans (Y.constTerm_congr_rat
  Y'.gradeOf_stringReversal ⟨_, mul_mem_ratMatrices γ.2.1 δ⁻¹.2.1 ⟨_, rfl⟩⟩ ⟨_, _,
  rfl⟩ (eq_iff_sub_mem.2 (Y.hasDegreeGe_zero_mul_stringMap_mul_sub γ.2.2 δ⁻¹.2.2)))
```
