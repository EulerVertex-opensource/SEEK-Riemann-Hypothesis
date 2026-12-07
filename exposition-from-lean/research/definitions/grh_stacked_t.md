---
type: definition
title: "Adelic matrix obtained by stacking a string-map adjoint and a second string map"
status: draft
depends_on: [grh_string_map, grh_std_form_2]
tags: [lean, lean-source-deps, grh-lean, native]
formal:
  system: lean4
  decl: "stackedT"
  module: "New.Seesaw.EdgePair"
  repo: "https://github.com/lsernau/grh-lean"
  rev: "72fead102f663d5c7a407964a13dc0cf9d977207"
  file: "New/Seesaw/EdgePair.lean"
  lines: "126-126"
  statement_hash: "34a423750576"
  proof_hash: "4d210c6d4dff"
uses_definitions: []
---

## Statement

Let $`E`$ be a CM number field with a chosen complex embedding $`\Phi_w`$ inducing each infinite place $`w`$. Write $`\mathbb A_E=\mathbb C^{V_E^\infty}\times\mathbb A_{E,f}`$, where $`V_E^\infty`$ is the set of infinite places of $`E`$ and $`\mathbb A_{E,f}`$ is the ring of finite adeles. Let $`\jmath_*`$ denote entrywise application of the diagonal embedding $`E\to\mathbb A_E`$, given by $`\Phi_w`$ at each infinite place and the canonical map at the finite adeles. Write $`M^{\mathrm H}`$ for conjugate transpose with respect to the adelic involution.

Let $`\iota,\iota',\iota''`$ be finite index types and let $`X,X',X_0`$ be types. Choose sign functions $`\varepsilon,\varepsilon',\varepsilon''`$ on the respective index types with values in $`\mathbb Z^\times`$, and let $`s,s',s''\in\mathbb N`$. Let $`V,V',V''`$ be spaces on the respective index types with these signs. Each space $`U`$, with index type $`I`$ and sign function $`\varepsilon_U`$, consists of a matrix $`J_U`$ over $`E`$ and a point $`x_U\in\mathrm{GL}_I(\mathbb A_E)`$ satisfying

```math
x_U^{\mathrm H}\jmath_*(J_U)x_U=J_{\varepsilon_U,\mathbb A}.
```

The matrix on the right is the [standard adelic sign form](grh_std_form_2.md); it is diagonal, with entries $`\varepsilon_U(i)`$ at every infinite place and with the identity matrix at the finite adeles.

Let $`N\in E`$ and take gradings $`Y,Y',Y''`$ of $`V,V',V''`$ with this common $`N`$, respective residual types $`X,X',X_0`$, and respective string lengths $`s,s',s''`$. A grading $`G`$ of a space $`U`$ with residual type $`R`$ and string length $`r`$ supplies a bijection $`R\sqcup\{0,\ldots,r-1\}\simeq I`$, the condition $`N\ne0`$ and $`\overline N=N`$, and a scalar $`c_G\in E`$ with $`c_G\ne0`$ and $`\overline{c_G}=c_G`$. It also requires that in the coordinates of the bijection, $`J_U`$ is block diagonal with the identity on $`R`$. For $`a,b\in\{0,\ldots,r-1\}`$ the string block has entry $`-N`$ if $`a+b=r-1`$ and $`a=b`$, entry $`1`$ if $`a+b=r-1`$ and $`a\ne b`$, and entry $`0`$ otherwise. The string block is empty when $`r=0`$.

For a source grading $`G`$ of length $`r`$ and a target grading $`H`$ of length $`t`$, define the [string map](grh_string_map.md) $`\mathsf T_{G,H}`$ in their grading coordinates by taking all entries involving a residual coordinate to be zero. The entry in target string row $`b\in\{0,\ldots,t-1\}`$ and source string column $`a\in\{0,\ldots,r-1\}`$ is zero unless their natural-number indices coincide. For coincident indices, the entry is the adelic image of the product of the two factors

```math
\begin{cases}
1,&\text{if } r\text{ is odd}\ \Longleftrightarrow\ 2a+1< r,\\
c_G,&\text{otherwise}
\end{cases}
\qquad\text{and}\qquad
\begin{cases}
-N,&2a+1=r,\\
1,&2a+1\ne r.
\end{cases}
```

Reindex the rows and columns by the target and source grading bijections, respectively. Put $`T=\mathsf T_{Y,Y'}`$ and $`T'=\mathsf T_{Y',Y''}`$, so the source scalars used are $`c_Y`$ and $`c_{Y'}`$, respectively. We write $`\mathbf T_{Y,Y',Y''}`$ for the stacked string map

```math
\mathbf T_{Y,Y',Y''}=
\begin{pmatrix}
\jmath_*(J_V^{-1})\,T^{\mathrm H}\,\jmath_*(J_{V'})\\
T'
\end{pmatrix}
\in\mathrm{Mat}_{(\iota\sqcup\iota'')\times\iota'}(\mathbb A_E).
```

Here $`J_V^{-1}`$ is taken over $`E`$ before applying $`\jmath_*`$. In the grading coordinates the string block is a reversal permutation matrix with nonzero weights, so $`J_V`$ is invertible. The upper rows are indexed by $`\iota`$ and the lower rows by $`\iota''`$. As a map on column vectors, the matrix sends $`z\in\mathbb A_E^{\iota'}`$ to the pair consisting of the form adjoint $`T^{\#}`$ of $`T`$ applied to $`z`$ and $`T'z`$.


## Formalization

[Pinned Lean declaration](https://github.com/lsernau/grh-lean/blob/72fead102f663d5c7a407964a13dc0cf9d977207/grh-compact/src/New/Seesaw/EdgePair.lean#L126-L126)

```lean
/-- The adelic map (T*, T') from V' to V⁻ ⊕ V'', for the frequency maps T : Y → Y' and T' : Y' →
Y'' with constant c. -/
def stackedT := fromRows (V.formAdjoint V' (Y.stringMap Y')) (Y'.stringMap Y'')
```
