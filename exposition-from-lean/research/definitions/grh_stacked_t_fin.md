---
type: definition
title: "Rescaled finite adelic coordinates of the stacked map"
status: draft
depends_on: [grh_fin_coord, grh_hom_at_point, grh_flip_sum, grh_stacked_t, grh_weil_data, grh_string_map, grh_norm_neg_one]
tags: [lean, lean-source-deps, grh-lean, native]
formal:
  system: lean4
  decl: "stackedTFin"
  module: "New.Seesaw.EdgePair"
  repo: "https://github.com/lsernau/grh-lean"
  rev: "72fead102f663d5c7a407964a13dc0cf9d977207"
  file: "New/Seesaw/EdgePair.lean"
  lines: "130-130"
  statement_hash: "1c19272bebc0"
  proof_hash: "9c1b88bdcfbf"
uses_definitions: []
---

## Statement

Let $`E`$ be a CM number field with a chosen complex embedding $`\Phi_w`$ inducing each infinite place $`w`$. Write $`\mathbb A_E=(\prod_{w\mid\infty}\mathbb C)\times\mathbb A_{E,f}`$ for its adele ring, $`\pi_f`$ for the finite projection, and $`\Delta`$ for the diagonal embedding of $`E`$, using $`\Phi_w`$ at the infinite places. A bar denotes the CM involution and its extension to the adeles. On matrices, $`\Delta`$ is applied entrywise, and $`H`$ denotes conjugate transpose.

Equip $`E`$ with [Weil data](grh_weil_data.md) $`\mathcal W_E`$. This includes the condition that $`E`$ contains a primitive $`5040`$th root of unity and a continuous unitary Hecke character $`\upsilon`$ of the ideles, trivial on $`E^\times`$. The character satisfies $`\upsilon(\bar z)=\upsilon(z)^{-1}`$ and, when the finite part of $`z`$ is an integral unit, $`\upsilon(z)=\prod_{w\mid\infty}z_w/|z_w|`$. Its value on the idele of the chosen local uniformizer is $`-1`$ at each finite place fixed by conjugation. The remaining data are $`j\in E`$ and a finite idele $`\alpha\in\mathbb A_{E,f}^{\times}`$ with $`\bar j=-j`$, $`\mathrm{Im}\Phi_w(j)>0`$ at every infinite place, and $`(1-j^{-1})/2`$ integral over $`\mathbb Z`$. At every finite place $`w`$, the multiplicative valuation of $`(j\alpha\bar\alpha)_w`$ is the element of the multiplicative valuation group with integer exponent $`\mathrm{ord}_{\mathfrak p_w}\mathfrak D_{E/\mathbb Q}`$, the multiplicity of $`\mathfrak p_w`$ in the different ideal $`\mathfrak D_{E/\mathbb Q}`$.

Take finite index sets $`\iota,\iota',\iota''`$ and sign functions $`\varepsilon,\varepsilon',\varepsilon''`$ on them with values in $`\mathbb Z^\times=\{1,-1\}`$. Let $`V,V',V''`$ be the corresponding framed spaces over $`E`$. Each such space $`U`$ has a Gram matrix $`J_U`$ over $`E`$ and an invertible adelic frame matrix $`x_U`$. The frame condition is that $`x_U^H\Delta(J_U)x_U`$ is the diagonal sign matrix at every infinite place and the identity at the finite places.

Take types $`X,X',X_0`$, lengths $`s,s',s''\in\mathbb N`$, and a common parameter $`N\in E`$. Let $`Y,Y',Y''`$ be gradings of $`V,V',V''`$ with these respective types and lengths. A grading of a space indexed by $`I`$, with residual type $`A`$ and length $`r`$, consists of a bijection $`A\sqcup\{0,\ldots,r-1\}\to I`$, the Gram-matrix condition below, the conditions $`N\ne0`$ and $`\bar N=N`$, and a scalar $`c\in E`$ satisfying $`c\ne0`$ and $`\bar c=c`$. In the basis identified by the bijection, the Gram matrix is the identity on $`A`$, has zero cross blocks, and has string entry at $`(a,b)`$ equal to $`0`$ if $`a+b\ne r-1`$, to $`-N`$ if $`a+b=r-1`$ and $`a=b`$, and to $`1`$ otherwise.

For gradings $`G,G'`$ of lengths $`r,r'`$ with the same $`N`$, define their [string map](grh_string_map.md) $`\mathsf T_{G,G'}`$ in the bases just described. Its entries are zero whenever either index belongs to a residual summand. At string row $`b\in\{0,\ldots,r'-1\}`$ and string column $`a\in\{0,\ldots,r-1\}`$, its entry is zero if $`b\ne a`$ as natural numbers. For $`b=a`$ it is $`\Delta(u_a v_a)`$, where $`u_a=1`$ if $`r`$ is odd exactly when $`2a+1< r`$, and $`u_a=c_G`$ otherwise, with $`c_G`$ the scalar of the source grading. The factor $`v_a`$ is $`-N`$ if $`2a+1=r`$ and $`1`$ otherwise. Thus a source string index with no matching target index contributes a zero column.

Put $`T=\mathsf T_{Y,Y'}`$ and $`T'=\mathsf T_{Y',Y''}`$. Form the [stacked string map](grh_stacked_t.md) $`\mathbf T=\mathbf T_{Y,Y',Y''}`$, the adelic matrix with rows in $`\iota\sqcup\iota''`$ and columns in $`\iota'`$ by stacking the adjoint of $`T`$, taken with respect to the original forms of $`V`$ and $`V'`$, above $`T'`$.

```math
\mathbf T=\begin{pmatrix}\Delta(J_V^{-1})\,T^H\,\Delta(J_{V'})\\ T'\end{pmatrix}.
```

Let $`W=V^-\oplus V''`$ be the [flipped orthogonal sum](grh_flip_sum.md). Its Gram matrix is $`\mathrm{diag}(-J_V,J_{V''})`$, with signs $`-\varepsilon`$ and $`\varepsilon''`$ on the respective summands. The frame $`x_W`$ is block diagonal with blocks $`x_{V^-}`$ and $`x_{V''}`$. The opposite-space frame $`x_{V^-}`$ is $`x_V`$ scaled by the idele with infinite components $`1`$ and finite component $`\bar\eta\bar\alpha/\alpha`$, where $`\eta`$ is the fixed [integral finite idele of norm](grh_norm_neg_one.md) $`-1`$, satisfying $`\bar\eta\eta=-1`$.

We write $`\mathbf t_{Y,Y',Y''}`$ for the function $`(\iota\sqcup\iota'')\times\iota'\to\mathbb A_{E,f}`$ given, for each row $`i`$ and column $`k`$, by

```math
\mathbf t_{Y,Y',Y''}(i,k)
=\alpha^{-1}\,\pi_f\!\left(\left[x_W^{-1}\mathbf T x_{V'}\right]_{i,k}\right).
```


## Formalization

[Pinned Lean declaration](https://github.com/lsernau/grh-lean/blob/72fead102f663d5c7a407964a13dc0cf9d977207/grh-compact/src/New/Seesaw/EdgePair.lean#L130-L130)

```lean
/-- The finite part of `stackedT`, in the frame coordinates of Hom(V', V⁻ ⊕ V''),
multiplied by α⁻¹. -/
def stackedTFin := finCoord (V'.homAtPoint (flipSum V V'') (stackedT Y Y' Y''))
```
