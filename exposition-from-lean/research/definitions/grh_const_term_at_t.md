---
type: definition
title: "Constant term at the string map of a twisted Weil translate"
status: draft
depends_on: [grh_grading_const_term, grh_grade_of, grh_twisted_pair_weil, grh_string_map, grh_space_2, grh_std_form_2, grh_grading_2, grh_weil_data, grh_raw_theta]
tags: [lean, lean-source-deps, grh-lean, native]
formal:
  system: lean4
  decl: "Grading.constTermAtT"
  module: "Lib.Weil.Periods.UnfoldingStep"
  repo: "https://github.com/lsernau/grh-lean"
  rev: "72fead102f663d5c7a407964a13dc0cf9d977207"
  file: "Lib/Weil/Periods/UnfoldingStep.lean"
  lines: "145-145"
  statement_hash: "b46a10dc2287"
  proof_hash: "71e40c9c04aa"
uses_definitions: []
---

## Statement

Let $`E`$ be a CM number field with a chosen complex embedding inducing each infinite place, and write $`\mathbb A_E`$ for its adele ring. Let $`\iota,\iota'`$ be finite index sets with sign functions $`\varepsilon\colon\iota\to\{\pm1\}`$ and $`\varepsilon'\colon\iota'\to\{\pm1\}`$. Let $`V,V'`$ be pointed Hermitian [spaces](grh_space_2.md) with these indices and signs. Each consists of a Gram matrix $`J`$ over $`E`$ and an invertible adelic frame $`x`$ satisfying $`x^*J_{\mathbb A}x=J_{\varepsilon,\mathbb A}`$, with the corresponding data $`J',x',\varepsilon'`$ for $`V'`$. Here the [standard form](grh_std_form_2.md) $`J_{\varepsilon,\mathbb A}`$ is diagonal with the specified signs at the infinite places and is the identity at the finite places.

Let $`X,X'`$ be sets, let $`s,s'\in\mathbb N`$, and let $`N\in E`$. Fix [gradings](grh_grading_2.md) $`Y`$ of $`V`$ and $`Y'`$ of $`V'`$ with the same parameter $`N`$. The gradings give bijections $`X\sqcup\{0,\ldots,s-1\}\simeq\iota`$ and $`X'\sqcup\{0,\ldots,s'-1\}\simeq\iota'`$, with a string of length zero interpreted as empty. In each grading the Gram matrix is the identity on the first summand, the cross blocks are zero, and the string block is zero off the antidiagonal, with entries $`1`$ on the antidiagonal except for the middle entry $`-N`$ when the string length is odd. The gradings require $`N\ne0`$ and $`\overline N=N`$ and each supply a nonzero conjugation-fixed scalar, denoted $`c_Y`$ and $`c_{Y'}`$. Write $`\mathrm{gr}_Y`$ and $`\mathrm{gr}_{Y'}`$ for the [grade functions](grh_grade_of.md). Each assigns grade zero on the first summand and integer grade $`m-1-2a`$ at string index $`a`$ in a string of length $`m`$.

Fix a [Weil datum](grh_weil_data.md) $`\mathcal W_E`$ on $`E`$. For each finite set $`n`$, let $`\alpha_n`$ be a continuous circle-valued character of the norm-one adeles of $`E`$ that is trivial on the rational norm-one elements. Put $`H=\mathrm{Hom}(V,V')`$, the pointed Hermitian space on $`\iota'\times\iota`$ with Gram matrix $`J'\otimes J^{-\mathsf T}`$, frame $`x'\otimes x^{-\mathsf T}`$ and signs $`(i',i)\mapsto\varepsilon'(i')\varepsilon(i)`$. Take $`f\in\mathcal S(H)`$, the $`L^1`$ Heisenberg vacuum model for $`H`$. For $`g\in G(E,\varepsilon)`$ and $`h\in G(E,\varepsilon')`$, set

```math
f_{g,h}=\alpha_\iota(\det h)\,\alpha_{\iota'}(\det g)^{-1}\,\omega_H(M\mapsto hMg^{-1})f.
```

Here $`G(E,\varepsilon)`$ is the product of one complex unitary group of $`\mathrm{diag}(\varepsilon)`$ for each infinite place and the unitary group of the identity form over the finite adeles on the index set $`\iota`$. The group for $`h`$ is defined with the primed data. The operator $`\omega_H`$ is the Weil action on $`\mathcal S(H)`$ used in the [determinant-twisted Weil representation of the pair](grh_twisted_pair_weil.md); thus $`f_{g,h}=\omega_{\mathbf a}(g,h)f`$ for the family $`\mathbf a=(\alpha_n)_n`$.

Let $`\mathsf T=\mathsf T_{Y,Y'}`$ be the [string map](grh_string_map.md), given by its matrix in the two graded bases. Every entry is zero except possibly the entries from a source string index $`a`$ to the target string index with the same numerical index, when $`0\le a<\min(s,s')`$. Such an entry is the diagonal adelic image of $`u_a v_a\in E`$, where

```math
u_a=\begin{cases}
1,&\text{if }s\text{ is odd}\ \Longleftrightarrow\ 2a+1< s,\\
c_Y,&\text{otherwise},
\end{cases}
\qquad
v_a=\begin{cases}
-N,&2a+1=s,\\
1,&2a+1\ne s.
\end{cases}
```

Let $`B=\mathbb A_E^{\iota'\times\iota}`$ and let $`B_0`$ be the coordinatewise diagonal image of $`E^{\iota'\times\iota}`$ in $`B`$. For $`r\in B`$, define the matrix $`M_+(r)`$ by

```math
(M_+(r))_{i',i}=\begin{cases}
r_{(i',i)},&\mathrm{gr}_{Y'}(i')-\mathrm{gr}_Y(i)>0,\\
0,&\mathrm{gr}_{Y'}(i')-\mathrm{gr}_Y(i)\le 0.
\end{cases}
```

Write $`\mathrm{vec}`$ for the identification of a matrix with its vector indexed by $`\iota'\times\iota`$. Let $`\varrho_H`$ be the Heisenberg operator on $`\mathcal S(H)`$ and use the evaluation convention $`F(z)=\theta^{\mathrm{raw}}_H(\varrho_H(z)F)`$ for $`F\in\mathcal S(H)`$, where $`\theta^{\mathrm{raw}}_H`$ is the [raw theta functional](grh_raw_theta.md). For each $`q\in B/B_0`$ let $`\tilde q\in B`$ be a fixed representative of $`q`$, and let $`\mu`$ be the Haar probability measure on the compact quotient $`B/B_0`$. We write $`C^{\mathsf T}_{Y,Y'}`$ for the constant term at the string map, the complex-valued function

```math
C^{\mathsf T}_{Y,Y'}(g,h)
=\int_{B/B_0}
\bigl[\varrho_H(\mathrm{vec}(x'^{-1}\mathsf Tx))f_{g,h}\bigr]
\bigl(\mathrm{vec}(x'^{-1}M_+(\tilde q)x)\bigr)\,d\mu(q),
```

which depends on $`\mathbf a`$ and $`f`$. The integral is a Bochner integral, with value zero if the integrand is not integrable.


## Formalization

[Pinned Lean declaration](https://github.com/lsernau/grh-lean/blob/72fead102f663d5c7a407964a13dc0cf9d977207/grh-compact/src/Lib/Weil/Periods/UnfoldingStep.lean#L145-L145)

```lean
/-- The constant term at T, along the maps of positive degree from Y to Y', of the Weil translate
ω(g,h)f, ω = `Space.twistedPairWeil` for α. -/
abbrev constTermAtT g h := Y.constTerm Y'.gradeOf (twistedPairWeil α (g, h) f) (Y.stringMap Y')
```
