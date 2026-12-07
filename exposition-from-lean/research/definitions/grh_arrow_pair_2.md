---
type: definition
title: "Data for a Pair of Consecutive Graded Lifts"
status: draft
depends_on: [grh_hyp_sum, grh_std_space_2, grh_grade_zero_part, grh_flip_sum, grh_grade_of, grh_rat_coord_matrix, grh_to_adele_2, grh_hyp_signs, grh_stacked_t, grh_weil_data, grh_grading_2, grh_string_map, grh_g_neg]
tags: [lean, lean-source-deps, grh-lean, native]
formal:
  system: lean4
  decl: "ArrowPair"
  module: "New.Seesaw.EdgePair"
  repo: "https://github.com/lsernau/grh-lean"
  rev: "72fead102f663d5c7a407964a13dc0cf9d977207"
  file: "New/Seesaw/EdgePair.lean"
  lines: "141-153"
  statement_hash: "0cadebc61991"
  proof_hash: "106ba8ba8f2c"
uses_definitions: []
---

## Statement

Let $`E`$ be a CM number field with a chosen complex embedding at each infinite place and with the specified [Weil data](grh_weil_data.md) $`\mathcal W_E`$. Write $`\mathbb A_E`$ for its adele ring and $`\iota:E\to\mathbb A_E`$ for the [diagonal embedding](grh_to_adele_2.md). Fix finite index sets $`m,m',m'',X,X'',X_0,q`$ and an index set $`X'`$. Let $`V,V',V''`$ be the spaces on $`m,m',m''`$ with sign functions $`\varepsilon,\varepsilon',\varepsilon''`$ valued in $`\mathbb Z^\times=\{1,-1\}`$. A space $`W`$ here carries a Gram matrix $`J_W`$ over $`E`$ and an invertible adelic frame $`x_W`$ with $`x_W^*\iota(J_W)x_W`$ equal to the diagonal sign matrix at every infinite place and the identity over the finite adeles. The superscript $`*`$ on a matrix denotes conjugate transpose.

Fix $`s,s',s''\in\mathbb N`$, a common $`N\in E`$, and [gradings](grh_grading_2.md) $`Y`$ of $`V`$ by $`(X,s)`$, $`Y'`$ of $`V'`$ by $`(X',s')`$, and $`Y''`$ of $`V''`$ by $`(X_0,s'')`$, all with parameter $`N`$. A grading by $`(D,r)`$ identifies the basis indices with $`D\sqcup\{0,\ldots,r-1\}`$. Its Gram matrix is the identity on $`D`$, with zero cross blocks. On the string the entry at $`(a,b)`$ is zero unless $`a+b=r-1`$, in which case it is $`1`$ for $`a\ne b`$ and $`-N`$ for $`a=b`$. The grading requires $`N\ne0`$ and $`\overline N=N`$ and carries a scalar $`c\in E`$ with $`c\ne0`$ and $`\overline c=c`$. The [grade function](grh_grade_of.md) $`\mathrm{gr}`$ is zero on $`D`$ and is the integer $`r-1-2a`$ on string index $`a`$.

Put $`\Lambda=m\sqcup m''`$ and $`B=(q\sqcup q)\sqcup(X\sqcup X'')`$. Let $`w:\Lambda\to\mathbb Z`$ be $`\mathrm{gr}_Y`$ on the first summand and $`\mathrm{gr}_{Y''}`$ on the second. The ambient space is the [flipped orthogonal sum](grh_flip_sum.md) $`W=V^-\oplus V''`$, with $`J_W=\mathrm{diag}(-J_V,J_{V''})`$. The model space is $`M=\mathbb H_q\oplus(I_X^-\oplus I_{X''})`$, the [orthogonal sum with a framed hyperbolic space](grh_hyp_sum.md), in the indicated block order. Here $`\mathbb H_q`$ is the hyperbolic space with Gram matrix $`\begin{pmatrix}0&1_q\\ 1_q&0\end{pmatrix}`$ on the two copies of $`q`$, with infinite signs $`s_q^{\pm}`$, namely $`+1`$ on the first copy and $`-1`$ on the second ([signs of the hyperbolic space](grh_hyp_signs.md)). The [standard definite space](grh_std_space_2.md) $`I_D`$ has Gram matrix and frame both equal to the identity matrix $`1_D`$, and the superscript minus negates the form.

For a finite set $`D`$, let $`G(D)`$ be the adelic unitary group for the identity form on $`D`$, and write $`g_{\mathrm{mat}}`$ for an element's adelic matrix. For a grading $`Z`$ of a space $`U`$ by $`(D,r)`$, write $`R_Z(g)`$ for the matrix in the given $`E`$-basis of $`U`$ that acts by $`g_{\mathrm{mat}}`$ on $`D`$ and by the identity on the string, using the indexing of $`Z`$. This is $`R_Z(g)=M_U(i_Z(g))`$, the [matrix in rational coordinates](grh_rat_coord_matrix.md) of the image of $`g`$ under the inclusion of the definite factor $`i_Z`$.

Let $`\mathsf T_{Y,Y'}:V\to V'`$ and $`\mathsf T_{Y',Y''}:V'\to V''`$ be the [adelic string maps](grh_string_map.md) for $`(Y,Y')`$ and $`(Y',Y'')`$. For a source grading of length $`r`$ and scalar $`c`$, the map has zero entries outside its string-to-string block. Within that block the entry in target row $`b`$ and source column $`a`$ is zero for $`b\ne a`$. For $`b=a`$ it is $`\iota(u_a v_a)`$, where $`u_a=1`$ if “$`r`$ is odd” and “$`2a+1< r`$” have the same truth value, and $`u_a=c`$ otherwise. The factor $`v_a`$ is $`-N`$ if $`2a+1=r`$ and $`1`$ otherwise. Write $`\mathbf T_{Y,Y',Y''}`$ for the [stacked string map](grh_stacked_t.md), the matrix on $`\Lambda\times m'`$ obtained by stacking the form adjoint of $`\mathsf T_{Y,Y'}`$, computed with $`J_V`$ and $`J_{V'}`$, above $`\mathsf T_{Y',Y''}`$.

```math
\mathbf T_{Y,Y',Y''}=\begin{pmatrix}\iota(J_V^{-1})\,\mathsf T_{Y,Y'}^*\,\iota(J_{V'})\\ \mathsf T_{Y',Y''}\end{pmatrix}.
```

An arrow pair $`\mathsf A`$ for $`(Y,Y',Y'')`$ with model data $`(X'',q)`$ consists of the following data, subject to the following requirements.

- A [weight-zero part](grh_grade_zero_part.md) $`Z_{\mathsf A}=(j,A)`$ of $`(W,w)`$ modelled on $`M`$. It consists of an injection $`j=j_Z:B\hookrightarrow\Lambda`$ and a matrix $`A=A_Z\in E^{\Lambda\times B}`$. For every $`i\in\Lambda`$, one has $`i\in j(B)`$ if and only if $`w(i)=0`$. For every $`i\in\Lambda`$ and $`b\in B`$, $`w(i)\ne0`$ implies $`A_{i,b}=0`$. The Gram identity is $`A^*J_W A=J_M`$. For every $`i,h\in\Lambda`$, $`(J_W)_{i,h}\ne0`$ implies $`w(i)+w(h)=0`$.
- It is required that $`s`$ be odd, $`s'=\max(s-1,0)`$, $`s''=\max(s'-1,0)`$, and $`c_{Y'}=c_Y`$. Both subtractions are truncated natural-number subtractions.
- It is required that $`|m|+|m''|`$ be even.
- A group homomorphism $`e=e_{\mathsf A}:G(X_0)\to G(X'')`$.
- It is required that $`\det(e(k))=\det(k)`$ for every $`k\in G(X_0)`$, as elements of $`\{u\in\mathbb A_E:u\overline u=1\}`$.
- It is required that the following intertwining identity hold for every $`g\in G(X)`$ and every $`k\in G(X_0)`$, with $`\iota(A)`$ taken entrywise.

  $`\displaystyle \mathrm{diag}\bigl(R_Y(g),R_{Y''}(k)\bigr)\,\iota(A) =\iota(A)\,\mathrm{diag}\bigl(1_{q\sqcup q},\mathrm{diag}(g_{\mathrm{mat}},e(k)_{\mathrm{mat}})\bigr).`$

  The block-diagonal factor on the right is the matrix of the element $`(1,(g^-,e(k)))`$ of the adelic unitary group of the orthogonal sum. On the $`I_X^-`$ block, the [sign-reversal identification](grh_g_neg.md) $`g\mapsto g^-`$ regards $`g`$ as an element for the opposite infinite signs and leaves its matrix $`g_{\mathrm{mat}}`$ unchanged.
- An injection $`\gamma=\gamma_{\mathsf A}:q\hookrightarrow\{\ell\in m':\mathrm{gr}_{Y'}(\ell)=1\}`$.
- It is required that the following entry identity hold for every $`a\in B`$ and every $`\ell\in m'`$. Let $`b_k\in B`$ be the index of $`k`$ in the second copy of $`q`$ in the hyperbolic block, and use $`\gamma(k)`$ as an underlying index in $`m'`$.

```math
(\mathbf T_{Y,Y',Y''})_{j(a),\ell}=\sum_{k\in q}
\begin{cases}
\iota\bigl(A_{j(a),b_k}\,c_{Y'}\bigr),&\ell=\gamma(k),\\
0,&\ell\ne\gamma(k).
\end{cases}
```

The sum is over the entire finite set $`q`$, with value zero when $`q`$ is empty.


## Formalization

[Pinned Lean declaration](https://github.com/lsernau/grh-lean/blob/72fead102f663d5c7a407964a13dc0cf9d977207/grh-compact/src/New/Seesaw/EdgePair.lean#L141-L153)

```lean
/-- Data for two consecutive lifts Y → Y' → Y'': an identification of the grade-zero part of V⁻
⊕ V'' with X⁻ ⊕ X'' plus q hyperbolic planes, compatible with U(X) × U(X₀) and with (T*,
T'). -/
structure ArrowPair where
  zeroPart : GradeZeroPart (flipSum V V'') (hypSum q (flipSum (stdSpace E X) (stdSpace E X'')))
    (Y.gradeOf ⊕ᵥ Y''.gradeOf)
  string_spec : Odd s ∧ s' = s - 1 ∧ s'' = s' - 1 ∧ Y'.c = Y.c
  even_card_add : Even (Fintype.card ι + Fintype.card ι'')
  embX : G (n := X₀) E 1 →* G (n := X'') E 1
  det_embX k : (embX k).det = k.det
  intertwines g k : fromBlocks (V.ratCoordMatrix (Y.inclX g)) 0 0
    (V''.ratCoordMatrix (Y''.inclX k)) * zeroPart.incl.map toAdele =
    zeroPart.incl.map toAdele * (G.sum (s := hypSigns q) (1, .sum (g.neg, embX k))).mat
  gradeOne : q ↪ {l // Y'.gradeOf l = 1}
  stackedT_apply a l : stackedT Y Y' Y'' (zeroPart.index a) l = ∑ k,
    ite (l = gradeOne k) ↑(zeroPart.incl (zeroPart.index a) (.inl (.inr k)) * Y'.c) 0
```
