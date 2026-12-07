---
type: definition
title: "Schur matrix of a family of rectangular matrices"
status: draft
depends_on: [grh_nabla_basis, grh_det_pow_2, grh_schur_det_exp, grh_row_subst, grh_std_tableau, grh_is_std_tableau_set, grh_alternant, grh_weyl_index_fam, grh_row_pos]
tags: [lean, lean-source-deps, grh-lean, native]
formal:
  system: lean4
  decl: "schur"
  module: "Lib.General.Algebra.ZerosCostDegree"
  repo: "https://github.com/lsernau/grh-lean"
  rev: "72fead102f663d5c7a407964a13dc0cf9d977207"
  file: "Lib/General/Algebra/ZerosCostDegree.lean"
  lines: "179-180"
  statement_hash: "373b6ffaf5bd"
  proof_hash: "40bf35ada0aa"
uses_definitions: []
---

## Statement

Let $`R`$ be a commutative ring, let $`\Phi`$ be a finite set, and let $`n_\tau`$ and $`n'_\tau`$ be finite row sets for each $`\tau\in\Phi`$. Given $`\kappa\colon\Phi\to(\mathbb N\to\mathbb N)`$ and a family of matrices $`z_\tau\in R^{n'_\tau\times n_\tau}`$, we define the Schur matrix $`S_\kappa(z)`$ over $`R`$ as follows.

For a finite set $`m`$, a natural number $`N`$, and a function $`k\colon\mathbb N\to\mathbb N`$, a filling assigns an ordered $`h`$-tuple of elements of $`m`$ to each $`j\in\mathrm{Fin}(k(h))`$ for each $`h\in\mathrm{Fin}(N)`$. The set $`\mathcal T^{\mathrm{std}}(m,N,k)`$ of [chosen standard tableaux](grh_std_tableau.md) consists of the fillings in the finite set $`s`$ chosen by Hilbert's $`\varepsilon`$-operator for the condition that $`s`$ be a [standard tableau set](grh_is_std_tableau_set.md) for $`(m,N,k)`$. This condition requires the associated minor products to be linearly independent and to span all filling minor products over every commutative ring. It also requires, for every $`M\in\mathbb N`$, every bijection $`e\colon\mathrm{Fin}(M)\simeq m`$, and every family $`x\colon m\to\mathbb C`$ of complex numbers, the identity

```math
\left(\sum_{T\in s}\prod_{h\in\mathrm{Fin}(N)}\prod_{j\in\mathrm{Fin}(k(h))}\prod_{a\in\mathrm{Fin}(h)}x(T(h,j,a))\right)A_M(x\circ e,0)
=A_M\!\left(x\circ e,\,q\mapsto\sum_{q< h< N}k(h)\right),
```

where $`0`$ is the zero exponent function and $`A_M`$ is the [alternant](grh_alternant.md) of an $`M`$-tuple of complex numbers. The choice is a set satisfying the condition if one exists and an arbitrary finite set of fillings otherwise.

For $`u=n`$ or $`u=n'`$, put $`r_\tau(u)=|u_\tau|`$ and let $`I_u=I_{u,\kappa}`$ be the set of [families of chosen standard tableaux](grh_weyl_index_fam.md), which choose one such standard filling at each $`\tau`$, with data $`(m,N,k)=(u_\tau,r_\tau(u),\kappa(\tau))`$. The rows of $`S_\kappa(z)`$ are indexed by $`I_{n'}`$ and its columns by $`I_n`$.

Write $`P_u`$ for the polynomial ring over $`R`$ in variables $`y^u_{\tau,a,c}`$ with $`\tau\in\Phi`$, $`a\in u_\tau`$, and $`c\in\mathbb N`$. For $`i\in I_u`$, the [blockwise product of tableau minors](grh_nabla_basis.md) is the polynomial

```math
b_i^{R,u,\kappa}=\prod_{\tau\in\Phi}\prod_{h\in\mathrm{Fin}(r_\tau(u))}\prod_{j\in\mathrm{Fin}(\kappa(\tau)(h))}
\det\!\left(y^u_{\tau,i_\tau(h,j,a),c}\right)_{a,c\in\mathrm{Fin}(h)}.
```

Let $`e^{\mathrm{sch}}_\tau`$ be the [Schur determinant exponent](grh_schur_det_exp.md): $`e^{\mathrm{sch}}_\tau=\kappa(\tau)(|n_\tau|)`$ when $`|n_\tau|<|n'_\tau|`$, and $`e^{\mathrm{sch}}_\tau=0`$ otherwise. Let $`Y_\tau`$ be the square matrix of the variables $`y^n_{\tau,a,c}`$ with all rows of $`n_\tau`$ in the order $`\iota_\tau(i)=\mathrm{num}_\tau^{-1}(i)`$ ($`0\le i<|n_\tau|`$) given by the inverse of the [fixed numbering](grh_row_pos.md) $`\mathrm{num}_\tau`$ and columns $`0,\ldots,|n_\tau|-1`$ in that order. Using this same row ordering $`\iota_\tau=\mathrm{num}_\tau^{-1}`$, let $`\Delta_n^{e^{\mathrm{sch}}}`$ be the [product of powers of block determinants](grh_det_pow_2.md), and define

```math
\Delta_n^{e^{\mathrm{sch}}}=\prod_{\tau\in\Phi}(\det Y_\tau)^{e^{\mathrm{sch}}_\tau},\qquad L\colon R^{I_n}\longrightarrow P_n,\qquad L(v)=\sum_{j\in I_n}v_j\,b_j^{R,n,\kappa}\,\Delta_n^{e^{\mathrm{sch}}}.
```

Writing $`Y`$ for the variables $`y^n`$ of $`P_n`$, let $`f\mapsto f(zY)`$ be the [row substitution](grh_row_subst.md) $`P_{n'}\to P_n`$, the $`R`$-algebra homomorphism sending each $`y^{n'}_{\tau,b,c}`$ to $`\sum_{a\in n_\tau}z_\tau(b,a)y^n_{\tau,a,c}`$. Let $`\sigma_L\colon P_n\to R^{I_n}`$ be a chosen section over the image of $`L`$, extended to $`P_n`$: $`\sigma_L(p)`$ is a preimage of $`p`$ under $`L`$ if one exists, and an arbitrary element of $`R^{I_n}`$ otherwise. Then for $`i\in I_{n'}`$ and $`j\in I_n`$ the entry is

```math
S_\kappa(z)_{ij}=\Bigl(\sigma_L\bigl(b_i^{R,n',\kappa}(zY)\bigr)\Bigr)_j.
```

The definition applies with empty index sets, using zero for empty sums and one for empty products and the determinant of the empty square matrix.


## Formalization

[Pinned Lean declaration](https://github.com/lsernau/grh-lean/blob/72fead102f663d5c7a407964a13dc0cf9d977207/grh-compact/src/Lib/General/Algebra/ZerosCostDegree.lean#L179-L180)

```lean
/-- The Schur matrix S_κ(z) of matrices z_τ of size n'_τ×n_τ: row i holds chosen coordinates of
b'_i(zy) in the family b_j(y)·∏_τ det(y_τ)^{d_τ}, d given by `schurDetExp`. -/
def schur := of (invFun (Fintype.linearCombination R
  (nablaBasis R n κ · * detPow R n (schurDetExp n n' κ))) ∘ rowSubst z ∘ nablaBasis R n' κ)
```
