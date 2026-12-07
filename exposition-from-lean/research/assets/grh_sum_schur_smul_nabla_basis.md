---
type: lemma
title: "Schur matrix expansion of a basis polynomial after row substitution"
status: draft
source:
  kind: note
depends_on: [grh_is_std_tableau_set_epsilon]
uses_definitions: [grh_schur_2, grh_nabla_basis, grh_det_pow_2, grh_schur_det_exp, grh_row_subst, grh_weyl_index_fam, grh_std_tableau, grh_is_std_tableau_set, grh_tableau_poly, grh_row_pos, grh_tableau]
tags: [lean, lean-source-deps, grh-lean, native]
formal:
  system: lean4
  decl: "sum_schur_smul_nablaBasis"
  module: "Lib.GLn.SchurModule.SchurMatrix"
  repo: "https://github.com/lsernau/grh-lean"
  rev: "72fead102f663d5c7a407964a13dc0cf9d977207"
  file: "Lib/GLn/SchurModule/SchurMatrix.lean"
  lines: "148-151"
  statement_hash: "74f7da922e0e"
  proof_hash: "d7d37db426cb"
---

## Statement

Let $`R`$ be a commutative ring, let $`\Phi`$ be a finite set, and let $`n_\tau`$ and $`n'_\tau`$ be finite row sets for each $`\tau\in\Phi`$. Write $`r_\tau=|n_\tau|`$ and $`r'_\tau=|n'_\tau|`$. Let $`\kappa_\tau\colon\mathbb N\to\mathbb N`$ be a family of column multiplicities. Assume that for every $`\tau`$, $`r_\tau\le r'_\tau`$ and $`\kappa_\tau(h)=0`$ whenever $`r_\tau< h< r'_\tau`$. Set $`d_\tau=\kappa_\tau(r_\tau)`$ if $`r_\tau< r'_\tau`$ and $`d_\tau=0`$ otherwise; this is the [Schur determinant exponent](../definitions/grh_schur_det_exp.md) $`e^{\mathrm{sch}}_\tau`$.

Let $`J=I_{n,\kappa}`$ and $`I=I_{n',\kappa}`$ be the [families of chosen standard tableaux](../definitions/grh_weyl_index_fam.md). An index in $`J`$ chooses, at each $`\tau`$, a filling in the set $`\mathcal T^{\mathrm{std}}(n_\tau,r_\tau,\kappa_\tau)`$ of [chosen standard tableaux](../definitions/grh_std_tableau.md), the finite set selected by the condition of being a [standard tableau set](../definitions/grh_is_std_tableau_set.md), with rows in $`n_\tau`$ and $`\kappa_\tau(h)`$ columns of height $`h`$ for each $`0\le h< r_\tau`$. The indices in $`I`$ use $`n'_\tau`$ and $`r'_\tau`$ in the same construction. Let $`b_j(y)=b_j^{R,n,\kappa}`$ and $`b'_i(y')=b_i^{R,n',\kappa}`$ be the corresponding [blockwise products of tableau minors](../definitions/grh_nabla_basis.md). Each is the product of the minors for all columns of its fillings, with the rows of each minor taken in the order of the entries of that column and the variable columns numbered $`0,\ldots,h-1`$ for a minor of size $`h`$.

The variables $`y_{(\tau,a),c}`$ are indexed by $`a\in n_\tau`$ and $`c\in\mathbb N`$ at each $`\tau`$, and $`y'`$ uses the analogous indices with $`n'_\tau`$. Let $`Y_\tau`$ be the square matrix of $`y`$ variables using every row in $`n_\tau`$ in a fixed enumeration of $`n_\tau`$ and columns $`0,\ldots,r_\tau-1`$. Put $`D(y)=\Delta_n^{d}=\prod_{\tau\in\Phi}\det(Y_\tau)^{d_\tau}`$, the [product of powers of block determinants](../definitions/grh_det_pow_2.md). Empty products and determinants of size zero equal $`1`$.

For every family of matrices $`z_\tau\in R^{n'_\tau\times n_\tau}`$ and every $`i\in I`$, the [Schur matrix](../definitions/grh_schur_2.md) $`S_\kappa(z)`$ satisfies the following identity in $`R[y]`$.

```math
\sum_{j\in J} S_\kappa(z)_{ij}\, b_j(y)D(y)=b'_i(zy).
```

Here $`b'_i(zy)`$ means the image of $`b'_i`$ under the [row substitution](../definitions/grh_row_subst.md) $`f\mapsto f(zy)`$, which replaces each $`y'_{(\tau,b),c}`$ with $`\sum_{a\in n_\tau}z_\tau(b,a)y_{(\tau,a),c}`$. The row $`S_\kappa(z)_{i,-}`$ is defined as $`\sigma_L(b'_i(zy))`$, where $`\sigma_L`$ is a chosen section of the linear map $`L\colon R^J\to R[y]`$ given by $`L(u)=\sum_{j\in J}u_j b_j(y)D(y)`$. This choice gives a preimage whenever one exists and has an arbitrary value outside the range.

## Proof

Write $`i=(i_\tau)_{\tau\in\Phi}\in I`$, so that each $`i_\tau`$ assigns an entry $`i_\tau(h,q,a)\in n'_\tau`$ to $`0\le h< r'_\tau`$, $`0\le q<\kappa_\tau(h)`$, and $`0\le a< h`$. By definition of the [blockwise product of tableau minors](../definitions/grh_nabla_basis.md),

```math
b'_i(y')=\prod_{\tau\in\Phi}\prod_{0\le h< r'_\tau}\prod_{0\le q<\kappa_\tau(h)}\det\!\bigl(y'_{(\tau,i_\tau(h,q,a)),c}\bigr)_{0\le a,c< h}.
```

Since [row substitution](../definitions/grh_row_subst.md) $`f\mapsto f(zy)`$ is an $`R`$-algebra homomorphism $`R[y']\to R[y]`$, it preserves products and determinants (via the Leibniz formula). Hence

```math
b'_i(zy)=\prod_{\tau\in\Phi}\prod_{0\le h< r'_\tau}\prod_{0\le q<\kappa_\tau(h)} M_{\tau,h,q},
\qquad
M_{\tau,h,q}=\det\!\left(\sum_{u\in n_\tau} z_\tau\bigl(i_\tau(h,q,a),u\bigr)\,y_{(\tau,u),c}\right)_{0\le a,c< h}.
```

Fix $`\tau\in\Phi`$. By hypothesis, $`r_\tau\le r'_\tau`$ and $`\kappa_\tau(h)=0`$ whenever $`r_\tau< h< r'_\tau`$; for such heights $`h`$ the inner product over $`0\le q<\kappa_\tau(h)`$ is empty and equals $`1`$. Splitting the product over $`0\le h< r'_\tau`$ into heights $`h< r_\tau`$ and height $`h=r_\tau`$ (which occurs in $`0\le h< r'_\tau`$ precisely when $`r_\tau< r'_\tau`$, with $`\kappa_\tau(r_\tau)=d_\tau`$ factors) therefore gives $`b'_i(zy)=\prod_{\tau\in\Phi} P_\tau Q_\tau`$, where

```math
P_\tau=\prod_{0\le h< r_\tau}\prod_{0\le q<\kappa_\tau(h)} M_{\tau,h,q},
\qquad
Q_\tau=\prod_{0\le q< d_\tau} M_{\tau,r_\tau,q}
```

(with $`Q_\tau=1`$ as an empty product when $`r_\tau=r'_\tau`$, since then $`d_\tau=0`$).

We first factor $`\det(Y_\tau)^{d_\tau}`$ out of $`Q_\tau`$ for each $`\tau\in\Phi`$. When $`r_\tau=r'_\tau`$, we have $`d_\tau=0`$ and $`Q_\tau=1=c_\tau\det(Y_\tau)^{d_\tau}`$ with $`c_\tau=1`$. When $`r_\tau< r'_\tau`$, let $`\mathrm{num}_\tau\colon n_\tau\xrightarrow{\sim}\{0,\ldots,r_\tau-1\}`$ be the [fixed numbering of rows](../definitions/grh_row_pos.md) at $`\tau`$ used to define $`Y_\tau`$, and put $`u_k=\mathrm{num}_\tau^{-1}(k)`$ for $`0\le k< r_\tau`$, so that $`(Y_\tau)_{k,c}=y_{(\tau,u_k),c}`$ for $`0\le k,c< r_\tau`$. For each $`0\le q< d_\tau`$, reindexing the sum over $`u\in n_\tau`$ along the bijection $`k\mapsto u_k`$ yields

```math
\sum_{u\in n_\tau} z_\tau\bigl(i_\tau(r_\tau,q,a),u\bigr)\,y_{(\tau,u),c}
=\sum_{k=0}^{r_\tau-1} z_\tau\bigl(i_\tau(r_\tau,q,a),u_k\bigr)\,(Y_\tau)_{k,c}
=\bigl(Z_{\tau,q}\,Y_\tau\bigr)_{a,c}
```

for all $`0\le a,c< r_\tau`$, where $`Z_{\tau,q}=\bigl(z_\tau(i_\tau(r_\tau,q,a),u_k)\bigr)_{0\le a,k< r_\tau}\in R^{r_\tau\times r_\tau}`$. By multiplicativity of the determinant over the commutative ring $`R[y]`$ (including $`r_\tau=0`$, where all $`0\times 0`$ determinants equal $`1`$), $`M_{\tau,r_\tau,q}=\det(Z_{\tau,q})\det(Y_\tau)`$. Multiplying over $`0\le q< d_\tau`$ gives $`Q_\tau=c_\tau\det(Y_\tau)^{d_\tau}`$ with $`c_\tau=\prod_{0\le q< d_\tau}\det(Z_{\tau,q})\in R`$.

Next we expand $`P_\tau`$ in the chosen standard tableaux at $`\tau`$. For each $`0\le h< r_\tau`$ and $`0\le q<\kappa_\tau(h)`$, expanding $`M_{\tau,h,q}`$ by the Leibniz formula and distributing the product over $`0\le a< h`$ across the finite sums over $`u\in n_\tau`$ gives

```math
\begin{aligned}
M_{\tau,h,q}
&=\sum_{\sigma\in S_h}\mathrm{sgn}(\sigma)\prod_{a=0}^{h-1}\sum_{u\in n_\tau} z_\tau\bigl(i_\tau(h,q,a),u\bigr)\,y_{(\tau,u),\sigma(a)} \\
&=\sum_{w\colon\{0,\ldots,h-1\}\to n_\tau}\left(\prod_{a=0}^{h-1} z_\tau\bigl(i_\tau(h,q,a),w(a)\bigr)\right)\sum_{\sigma\in S_h}\mathrm{sgn}(\sigma)\prod_{a=0}^{h-1} y_{(\tau,w(a)),\sigma(a)} \\
&=\sum_{w\colon\{0,\ldots,h-1\}\to n_\tau}\left(\prod_{a=0}^{h-1} z_\tau\bigl(i_\tau(h,q,a),w(a)\bigr)\right)\det\!\bigl(y_{(\tau,w(a)),c}\bigr)_{0\le a,c< h}.
\end{aligned}
```

(When $`h=0`$, there is a single map $`w\colon\varnothing\to n_\tau`$, the empty product is $`1`$, and the $`0\times 0`$ determinant is $`1`$, so the identity holds as $`1=1`$.) A [tableau](../definitions/grh_tableau.md) $`T\in\mathcal T(n_\tau,r_\tau,\kappa_\tau)`$ consists precisely of a choice of a map $`T(h,q)\colon\{0,\ldots,h-1\}\to n_\tau`$ for every $`0\le h< r_\tau`$ and $`0\le q<\kappa_\tau(h)`$, and $`\mathcal T(n_\tau,r_\tau,\kappa_\tau)`$ is finite since $`n_\tau`$ is finite. Multiplying the expansions of $`M_{\tau,h,q}`$ over $`0\le h< r_\tau`$ and $`0\le q<\kappa_\tau(h)`$ and distributing over finite sums therefore gives

```math
P_\tau=\sum_{T\in\mathcal T(n_\tau,r_\tau,\kappa_\tau)} \alpha_\tau(T)\,\Delta_T^{(\tau)}(y),
```

where $`\alpha_\tau(T)=\prod_{0\le h< r_\tau}\prod_{0\le q<\kappa_\tau(h)}\prod_{0\le a< h} z_\tau(i_\tau(h,q,a),T(h,q,a))\in R`$ and

```math
\Delta_T^{(\tau)}(y)=\prod_{0\le h< r_\tau}\prod_{0\le q<\kappa_\tau(h)}\det\!\bigl(y_{(\tau,T(h,q,a)),c}\bigr)_{0\le a,c< h}\in R[y]
```

is the [tableau polynomial](../definitions/grh_tableau_poly.md) of $`T`$ with row map $`u\mapsto(\tau,u)`$. (This also holds when $`r_\tau=0`$, where $`P_\tau=1`$ and $`\mathcal T(n_\tau,0,\kappa_\tau)`$ consists of the unique empty tableau $`T_0`$ with $`\alpha_\tau(T_0)=1`$ and $`\Delta_{T_0}^{(\tau)}(y)=1`$.)

By [the chosen standard tableaux form a standard tableau set](grh_is_std_tableau_set_epsilon.md), applied to the finite set $`n_\tau`$, height bound $`r_\tau\in\mathbb N`$, and multiplicity function $`\kappa_\tau`$, the finite set $`\mathcal T^{\mathrm{std}}(n_\tau,r_\tau,\kappa_\tau)`$ is a [standard tableau set](../definitions/grh_is_std_tableau_set.md) for $`(n_\tau,r_\tau,\kappa_\tau)`$. By clause 1 of that definition over the commutative ring $`R`$, for every $`T\in\mathcal T(n_\tau,r_\tau,\kappa_\tau)`$ the single-block tableau polynomial $`\Delta_T\in R[X_{u,c}\mid u\in n_\tau,\,c\in\mathbb N]`$ (with the identity row map) lies in the $`R`$-linear span of $`\{\Delta_U : U\in\mathcal T^{\mathrm{std}}(n_\tau,r_\tau,\kappa_\tau)\}`$. Applying the $`R`$-algebra homomorphism $`\iota_\tau\colon R[X_{u,c}\mid u\in n_\tau,\,c\in\mathbb N]\to R[y]`$ defined by $`X_{u,c}\mapsto y_{(\tau,u),c}`$, which sends $`\Delta_T`$ to $`\Delta_T^{(\tau)}(y)`$ since it preserves products and determinants, we see that each $`\Delta_T^{(\tau)}(y)`$ is an $`R`$-linear combination of $`\{\Delta_U^{(\tau)}(y) : U\in\mathcal T^{\mathrm{std}}(n_\tau,r_\tau,\kappa_\tau)\}`$. Substituting these combinations into the expression for $`P_\tau`$ yields scalars $`\gamma_\tau(U)\in R`$ such that

```math
P_\tau=\sum_{U\in\mathcal T^{\mathrm{std}}(n_\tau,r_\tau,\kappa_\tau)} \gamma_\tau(U)\,\Delta_U^{(\tau)}(y).
```

Combining all blocks $`\tau\in\Phi`$ and collecting the full-height determinants into $`D(y)=\prod_{\tau\in\Phi}\det(Y_\tau)^{d_\tau}`$ gives

```math
b'_i(zy)=\left(\prod_{\tau\in\Phi} c_\tau\right)\left(\prod_{\tau\in\Phi}\sum_{U_\tau\in\mathcal T^{\mathrm{std}}(n_\tau,r_\tau,\kappa_\tau)} \gamma_\tau(U_\tau)\,\Delta_{U_\tau}^{(\tau)}(y)\right)D(y).
```

Since $`\Phi`$ and every $`\mathcal T^{\mathrm{std}}(n_\tau,r_\tau,\kappa_\tau)`$ are finite, expanding the product of finite sums over $`\tau\in\Phi`$ sums over $`J=I_{n,\kappa}=\prod_{\tau\in\Phi}\mathcal T^{\mathrm{std}}(n_\tau,r_\tau,\kappa_\tau)`$:

```math
b'_i(zy)=\sum_{j\in J}\left(\prod_{\tau\in\Phi} c_\tau\,\gamma_\tau(j_\tau)\right)\left(\prod_{\tau\in\Phi}\Delta_{j_\tau}^{(\tau)}(y)\right)D(y)=\sum_{j\in J} u_j\,b_j(y)D(y)=L(u),
```

with $`u_j=\prod_{\tau\in\Phi} c_\tau\,\gamma_\tau(j_\tau)\in R`$ and $`\prod_{\tau\in\Phi}\Delta_{j_\tau}^{(\tau)}(y)=b_j(y)`$ by definition of $`b_j`$. (When $`\Phi=\varnothing`$, $`J`$ has a single empty family with $`u_j=1`$, $`b_j(y)=1`$, $`D(y)=1`$, and $`b'_i(zy)=1`$, so the identity holds as well.)

Thus $`b'_i(zy)`$ lies in the range of $`L`$. By the defining property of the chosen section $`\sigma_L`$ and the definition of the [Schur matrix](../definitions/grh_schur_2.md) $`S_\kappa(z)`$,

```math
\sum_{j\in J} S_\kappa(z)_{ij}\,b_j(y)D(y)=L\bigl(\sigma_L(b'_i(zy))\bigr)=b'_i(zy).
```

## Formalization

[Pinned Lean declaration](https://github.com/lsernau/grh-lean/blob/72fead102f663d5c7a407964a13dc0cf9d977207/grh-compact/src/Lib/GLn/SchurModule/SchurMatrix.lean#L148-L151)

```lean
/-- Under the condition `FitsRanks` on n, n', κ, row i of the Schur matrix expands the
substituted basis polynomial: b'_i(zy) = Σ_j S_κ(z)_{ij} b_j(y) ∏_τ det(y_τ)^{d_τ}, with d
given by `schurDetExp`. -/
@[simp ← low] lemma sum_schur_smul_nablaBasis : ∑ j,
  schur κ z i j • (nablaBasis R n κ j * detPow R n (schurDetExp n n' κ)) =
  rowSubst z (nablaBasis R _ κ i) := invFun_eq (nabla_le_span_nablaBasis_mul_detPow _
  (diagramWeight_eq_of_fitsRanks h ▸ rowSubst_mem_nabla _ prod_tableauPoly_mem_nabla))
```
