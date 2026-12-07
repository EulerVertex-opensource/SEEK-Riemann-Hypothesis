---
type: definition
title: "Survival of an adelic matrix under the graded bicharacter test"
status: draft
depends_on: [grh_unipotent, grh_grade_of, grh_rat_coord_matrix, grh_hom_bicharacter, grh_string_map, grh_weil_data, grh_space_2, grh_grading_2]
tags: [lean, lean-source-deps, grh-lean, native]
formal:
  system: lean4
  decl: "Grading.Survives"
  module: "Lib.Weil.Periods.UnfoldingStep"
  repo: "https://github.com/lsernau/grh-lean"
  rev: "72fead102f663d5c7a407964a13dc0cf9d977207"
  file: "Lib/Weil/Periods/UnfoldingStep.lean"
  lines: "35-38"
  statement_hash: "0920baf38366"
  proof_hash: "c27f6d6c37ce"
uses_definitions: []
---

## Statement

Let $`E`$ be a CM number field with a chosen complex embedding inducing each infinite place, and fix a [Weil datum](grh_weil_data.md) $`\mathcal W_E`$ on $`E`$. Write $`\mathbb A=\mathbb A_E`$ for its adele ring. Let $`\iota,\iota'`$ be finite index sets with sign functions $`\varepsilon\colon\iota\to\mathbb Z^\times`$ and $`\varepsilon'\colon\iota'\to\mathbb Z^\times`$. Let $`V`$ and $`V'`$ be the corresponding [spaces](grh_space_2.md) with adelic frames $`x`$ and $`x'`$. Each space has a Gram matrix over $`E`$ whose adelic image in its chosen frame is diagonal with the given signs at every infinite place and is the identity at the finite places.

Let $`X,X'`$ be sets, $`s\in\mathbb N`$, and $`N\in E`$. Fix [gradings](grh_grading_2.md) $`Y`$ of $`V`$ with complementary index set $`X`$ and string length $`s`$, and $`Y'`$ of $`V'`$ with complementary index set $`X'`$ and string length $`s'=\max(s-1,0)`$, both with parameter $`N`$. Such a grading of length $`\ell`$ identifies the indices with the disjoint union of the complementary indices and $`\{0,\ldots,\ell-1\}`$. In these indices the Gram matrix is the identity on the complement, has zero cross terms, and pairs string indices $`a,b`$ by zero unless $`a+b=\ell-1`$, in which case the entry is $`1`$ for $`a\ne b`$ and $`-N`$ for $`a=b`$. The grading requires $`N\ne0`$ and $`\overline N=N`$ and supplies a scalar $`c\ne0`$ with $`\overline c=c`$. Write $`\mathrm{gr}_Y`$ for the [integer grade](grh_grade_of.md), which is zero on $`X`$ and has integer value $`s-1-2a`$ at source string index $`a`$.

Write $`\mathsf T=\mathsf T_{Y,Y'}\in\mathrm{Mat}_{\iota'\times\iota}(\mathbb A)`$ for the [string map](grh_string_map.md). Its entries are the diagonal adelic images of entries over $`E`$. The only possibly nonzero entries are between source and target string indices with the same numerical value $`a`$. At such an entry the coefficient is the product of two factors. The first is $`1`$ if the equivalence “$`s`$ is odd if and only if $`2a+1< s`$” holds, and is the scalar $`c`$ of $`Y`$ otherwise. The second is $`-N`$ if $`2a+1=s`$ and $`1`$ otherwise.

The group $`G(E,\varepsilon)`$ is the product of the complex unitary groups for $`\mathrm{diag}(\varepsilon)`$ over the infinite places and the finite adelic unitary group for the identity form. For $`u\in G(E,\varepsilon)`$ let $`M_V(u)=xux^{-1}`$ be its [adelic matrix in rational coordinates](grh_rat_coord_matrix.md). The [unipotent subgroup](grh_unipotent.md) $`N_Y`$ consists of those $`u`$ for which $`(M_V(u)-I)_{ba}=0`$ whenever $`\mathrm{gr}_Y(b)\le \mathrm{gr}_Y(a)`$. Write $`\beta_{V,V'}(A,B)`$ for the [Hom-space bicharacter](grh_hom_bicharacter.md). It evaluates the adelic Heisenberg bicharacter of sign function $`(b,a)\mapsto\varepsilon'(b)\varepsilon(a)`$ on the vectors of entries of $`x'^{-1}Ax`$ and $`x'^{-1}Bx`$, in that order.

For a matrix $`M`$ with row weights $`p`$ and column weights $`q`$, recall that $`M`$ has degree at least $`d`$ for the weights $`(p,q)`$ when $`M_{ba}=0`$ for every row $`b`$ and column $`a`$ with $`p(b)< q(a)+d`$. Given any $`D\colon\iota'\to\mathbb Z`$ and $`w\in\mathrm{Mat}_{\iota'\times\iota}(\mathbb A)`$, we say that $`w`$ survives for $`(Y,Y',D)`$ if

```math
\forall u\in N_Y,\quad
\Bigl(M_V(u)-I\text{ has degree}\ge 2\text{ for }(\mathrm{gr}_Y,\mathrm{gr}_Y)\ \land\
w(M_V(u)-I)\text{ has degree}\ge 1\text{ for }(D,\mathrm{gr}_Y)\Bigr)
\ \Longrightarrow\ 
\beta_{V,V'}(\mathsf TM_V(u),\mathsf T)=\beta_{V,V'}(wM_V(u),w).
```


## Formalization

[Pinned Lean declaration](https://github.com/lsernau/grh-lean/blob/72fead102f663d5c7a407964a13dc0cf9d977207/grh-compact/src/Lib/Weil/Periods/UnfoldingStep.lean#L35-L38)

```lean
/-- β(Tu, T) = β(wu, w) for every unipotent u with u − 1 of degree ≥ 2 and w(u − 1) of degree ≥
1 for target weights D; T = `Grading.stringMap`. -/
abbrev Grading.Survives D w := ∀ u ∈ Y.unipotent,
  HasDegreeGe Y.gradeOf Y.gradeOf 2 (V.ratCoordMatrix u - 1) ∧ HasDegreeGe D Y.gradeOf 1
  (w * (V.ratCoordMatrix u - 1)) → V.homBicharacter V' (Y.stringMap Y' * V.ratCoordMatrix u)
  (Y.stringMap Y') = V.homBicharacter V' (w * V.ratCoordMatrix u) w
```
