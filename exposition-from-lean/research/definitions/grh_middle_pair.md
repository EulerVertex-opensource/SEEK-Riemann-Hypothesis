---
type: definition
title: "Middle arrow pair for string lengths s, s−1, s−2 removing the middle hyperbolic plane"
status: draft
depends_on: [grh_arrow_pair_2, grh_cm_type_2, grh_weil_data, grh_hyp_sum, grh_flip_sum, grh_std_space_2, grh_grade_zero_part, grh_grade_of, grh_rat_coord_matrix, grh_to_adele_2, grh_stacked_t, grh_string_map, grh_grade_zero_part_splitting]
tags: [lean, lean-source-deps, grh-lean, native]
formal:
  system: lean4
  decl: "middlePair"
  module: "New.Seesaw.EdgePair"
  repo: "https://github.com/lsernau/grh-lean"
  rev: "72fead102f663d5c7a407964a13dc0cf9d977207"
  file: "New/Seesaw/EdgePair.lean"
  lines: "237-245"
  statement_hash: "685987f17c38"
  proof_hash: "3be88013d0fd"
uses_definitions: [grh_incl_matrix]
---

## Statement

Setting. $`E`$ is a CM field with [a CM type](grh_cm_type_2.md) and [Weil data](grh_weil_data.md) $`\mathcal W_E`$. $`V, V', V''`$ are signed Hermitian spaces on finite index sets $`\iota,\iota',\iota''`$. $`Y, Y', Y''`$ are gradings of $`V, V', V''`$ with common $`N`$, string lengths $`s, s', s''`$, and finite parts indexed by $`X, X', X_0`$. Section hypotheses: $`H`$ is the condition that $`s`$ is odd, $`s'=s-1`$, $`s''=s'-1`$ and $`c_{Y'}=c_Y`$. $`H'`$ is the condition that $`\#\iota+\#\iota''`$ is even. Extra hypothesis $`h`$: $`s\ne1`$. All divisions below are natural-number floor division. Since $`s`$ is odd and $`s''=s-2`$, $`s/2=(s-1)/2`$ and $`s''/2=(s-3)/2`$. Because $`s\ne1`$ and $`s`$ is odd, $`s\ge3`$.

The middle pair for $`h`$ is an [arrow pair](grh_arrow_pair_2.md) $`\mathsf A`$ for $`(Y,Y',Y'')`$ with model data $`(X_0,\{\ast\})`$. So $`X''=X_0`$ and $`q=\{\ast\}`$ is a one-point set (one hyperbolic plane). Let $`V_{\mathrm{gen}}=\mathbb H_{\{\ast\}}\oplus\bigl(I_X^-\oplus I_{X_0}\bigr)`$, the [sum with a hyperbolic space](grh_hyp_sum.md) of the [flipped orthogonal sum](grh_flip_sum.md) of the [standard definite spaces](grh_std_space_2.md) $`I_X`$ and $`I_{X_0}`$. This is the orthogonal sum of one hyperbolic plane (Gram block $`\begin{pmatrix}0&1\\1&0\end{pmatrix}`$, signs $`+1,-1`$) with the space with Gram matrix $`(-I_X)\oplus I_{X_0}`$. That second part is not definite when both $`X`$ and $`X_0`$ are nonempty. Index data, with $`e_Y\colon X\sqcup\{0,\dots,s-1\}\xrightarrow{\sim}\iota`$ the grading bijection of $`Y`$ (and similarly for $`Y'`$, $`Y''`$): $`z:=e_Y(s/2)`$, with $`s/2`$ in the string part, viewed in $`\iota\sqcup\iota''`$ and taken as a constant map on the one-point set; it is the middle string index of $`Y`$ in $`\iota\sqcup\iota''`$. $`z':=e_{Y''}(s''/2)`$, viewed in $`\iota\sqcup\iota''`$ and taken as a constant map on the one-point set; it is the middle string index of $`Y''`$ in $`\iota\sqcup\iota''`$. $`j\colon X\sqcup X_0\to\iota\sqcup\iota''`$ is the map equal to $`e_Y`$ on $`X`$ and to $`e_{Y''}`$ on $`X_0`$. Write $`e_a`$ for the standard basis vector at index $`a`$.

Fields:
1. $`Z_{\mathsf A}=(j_Z,A_Z)`$ is a [weight-zero part](grh_grade_zero_part.md) of $`V^-\oplus V''`$, with the weight equal to $`\mathrm{gr}_Y`$ on $`\iota`$ and to $`\mathrm{gr}_{Y''}`$ on $`\iota''`$ ([grade of a basis index](grh_grade_of.md)), modelled on $`V_{\mathrm{gen}}`$. Its components are:
- the index map $`j_Z\colon(\{\ast\}\sqcup\{\ast\})\sqcup(X\sqcup X_0)\hookrightarrow\iota\sqcup\iota''`$ is $`z\sqcup z'\sqcup j`$, and its injectivity is required.
- an index lies in the image of $`j_Z`$ if and only if its weight is $`0`$. This is required.
- the matrix $`A_Z\in M_{(\iota\sqcup\iota'')\times((\{\ast\}\sqcup\{\ast\})\sqcup(X\sqcup X_0))}(E)`$ is the block matrix $`\begin{pmatrix}\begin{pmatrix}C_1&C_2\end{pmatrix}&C_3\end{pmatrix}`$. The columns are $`C_1=(2N)^{-1}(e_z-e_{z'})`$, $`C_2=e_z+e_{z'}`$, and $`C_3=P_j`$, the matrix of the index map $`j`$, that is, the standard columns at the $`X`$ and $`X_0`$ indices.
- $`A_Z(a,b)=0`$ whenever the weight of $`a`$ is not $`0`$. This is required.
- $`A_Z^{\mathrm H}\,J_{V^-\oplus V''}\,A_Z=J_{V_{\mathrm{gen}}}`$. This is required.
- if $`J(a,b)\ne0`$ then the weights of $`a`$ and $`b`$ add to $`0`$. This is required.
2. The string condition is $`H`$.
3. The parity condition is $`H'`$.
4. The embedding $`e_{\mathsf A}`$ is the identity homomorphism of $`G(E,\mathbf 1)`$, the group for $`X_0=X''`$.
5. $`\det e_{\mathsf A}(k)=\det k`$. This is required.
6. For all $`g`$ and $`k`$: $`\begin{pmatrix}M_V(i_Y(g))&0\\0&M_{V''}(i_{Y''}(k))\end{pmatrix}\cdot A_{Z,\mathbb A}=A_{Z,\mathbb A}\cdot\mathrm{diag}\bigl(1,\mathrm{diag}(g^-,e_{\mathsf A}(k))\bigr)`$. Here $`M_V`$ is the [matrix in rational coordinates](grh_rat_coord_matrix.md), $`i_Y`$ is the inclusion of the definite factor of $`Y`$, $`A_{Z,\mathbb A}`$ is the image of $`A_Z`$ under the [diagonal embedding](grh_to_adele_2.md) $`E\to\mathbb A_E`$ applied entrywise, $`g^-`$ is $`g`$ viewed in the group of the negated signs, and the last factor is the matrix of the block sum. This is required.
7. The grade-one injection $`\gamma_{\mathsf A}\colon\{\ast\}\hookrightarrow\{l\in\iota' : \mathrm{gr}_{Y'}(l)=1\}`$ sends the point to $`e_{Y'}(s''/2)`$, with $`s''/2`$ in the string part. That this index has grade $`1`$ is required. Injectivity is trivial.
8. For every $`a`$ and $`l`$,
   $`\mathbf T_{Y,Y',Y''}(j_Z(a),l)=\sum_{k\in\{\ast\}}\begin{cases}\bigl(A_Z(j_Z(a),k_2)\,c_{Y'}\bigr)_{\mathbb A}&\text{if }l=\gamma_{\mathsf A}(k),\\0&\text{otherwise,}\end{cases}`$
   where $`\mathbf T_{Y,Y',Y''}`$ is the [stacked string map](grh_stacked_t.md), $`x\mapsto x_{\mathbb A}`$ is the diagonal embedding $`E\to\mathbb A_E`$, and $`k_2`$ is the copy of $`k`$ in the second one-point set. The column indexed by $`k_2`$ is the second hyperbolic basis vector $`C_2`$. This is required.


## Formalization

[Pinned Lean declaration](https://github.com/lsernau/grh-lean/blob/72fead102f663d5c7a407964a13dc0cf9d977207/grh-compact/src/New/Seesaw/EdgePair.lean#L237-L245)

```lean
/-- The pair data for strings of lengths s, s − 1 (even), s − 2: one hyperbolic plane, spanned
by the middle vectors z of Y and z'' of Y'', is removed. -/
def middlePair (h : s ≠ 1) :
  ArrowPair X₀ Unit Y Y' Y'' := let z _ := Sum.inl (Y.indexEquiv (.inr ⟨s / 2, by grind⟩))
  let z' _ := Sum.inr (Y''.indexEquiv (.inr ⟨s'' / 2, by grind⟩))
  let j := Sum.map (Y.indexEquiv ∘ .inl) (Y''.indexEquiv ∘ .inl)
  by use ⟨⟨z ⊕ᵥ z' ⊕ᵥ j, ?_⟩, ?_, fromCols (fromCols ((2 * N)⁻¹ • (inclMatrix E z - inclMatrix E
    z')) (inclMatrix E z + inclMatrix E z')) (inclMatrix E j), ?_, ?_, ?_⟩, H, H', .id _, ?_, ?_,
    ⟨fun _ ↦ ⟨Y'.indexEquiv (.inr ⟨s'' / 2, by grind⟩), ?_⟩, ?_⟩ <;> simp +zetaDelta
    [↓reindex_equiv Y.indexEquiv, ↓reindex_equiv Y'.indexEquiv, Y.2, ↓reindex_equiv Y''.indexEquiv,
    ↓Y.formAdjoint_apply Y', Y''.2, apply_ite star] <;> grind [Y.3]
```
