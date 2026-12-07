---
type: lemma
title: "Right multiplication of Schur matrices with a determinant factor"
status: draft
source:
  kind: note
depends_on: [grh_schur_eq_of_expansion, grh_sum_schur_smul_nabla_basis, grh_fits_ranks_refl]
uses_definitions: [grh_schur_2, grh_schur_det_exp, grh_det_pow_2, grh_row_subst, grh_fits_ranks]
tags: [lean, lean-source-deps, grh-lean, native]
formal:
  system: lean4
  decl: "schur_mul_right"
  module: "Lib.GLn.SchurModule.SchurMatrix"
  repo: "https://github.com/lsernau/grh-lean"
  rev: "72fead102f663d5c7a407964a13dc0cf9d977207"
  file: "Lib/GLn/SchurModule/SchurMatrix.lean"
  lines: "168-170"
  statement_hash: "bf8621df9e28"
  proof_hash: "303a24294c8e"
---

## Statement

Let $`R`$ be a commutative ring, let $`\Phi`$ be a finite set, and for each $`\tau\in\Phi`$ let $`n_\tau`$ and $`n'_\tau`$ be finite row-index sets. Write $`r_\tau=|n_\tau|`$ and $`r'_\tau=|n'_\tau|`$. Let $`\kappa_\tau\colon\mathbb N\to\mathbb N`$ be given for each $`\tau`$. Assume that for every $`\tau`$ we have $`r_\tau\le r'_\tau`$ and that $`\kappa_\tau(h)=0`$ for every natural number $`h`$ with $`r_\tau< h< r'_\tau`$. Let $`d_\tau=e^{\mathrm{sch}}_\tau`$ be the [Schur determinant exponent](../definitions/grh_schur_det_exp.md): $`d_\tau=\kappa_\tau(r_\tau)`$ if $`r_\tau< r'_\tau`$, and $`d_\tau=0`$ otherwise.

Write $`S_\kappa`$ for the [Schur matrix](../definitions/grh_schur_2.md). Its row and column indices are the families of chosen standard fillings for the target and source row sets, respectively. At each place, these fillings have $`\kappa_\tau(h)`$ columns of height $`h`$ for each $`h`$ strictly below the corresponding rank. Each filling family gives a polynomial by taking the product of its column minors over all places. Each minor uses the entries of that column as its row tuple and the first $`h`$ variable columns. For the pair $`(n,n')`$, row $`i`$ of $`S_\kappa(z)`$ is obtained by applying a chosen section of the coefficient-to-polynomial map to the polynomial for filling $`i`$ after row substitution by $`z`$. The coefficient-to-polynomial map forms the linear combination of the source filling polynomials multiplied by the common factor $`\prod_\tau\det(Y_\tau)^{d_\tau}`$, where $`Y_\tau`$ uses all source rows in the fixed enumeration and the first $`r_\tau`$ variable columns. Here the chosen section selects a preimage when one exists and an arbitrary value otherwise.

For every family $`z=(z_\tau)_{\tau\in\Phi}`$ with $`z_\tau\in R^{n'_\tau\times n_\tau}`$ and every family $`g=(g_\tau)_{\tau\in\Phi}`$ with $`g_\tau\in R^{n_\tau\times n_\tau}`$, write $`zg=(z_\tau g_\tau)_{\tau\in\Phi}`$. Then

```math
S_\kappa(zg)=\left(\prod_{\tau\in\Phi}\det(g_\tau)^{d_\tau}\right)\,\bigl(S_\kappa(z)S_\kappa(g)\bigr),
```

where the prefactor multiplies every entry of the matrix product.

## Proof

Write $`B'_i`$ and $`B_j`$ for the filling polynomials for $`n'`$ and $`n`$, respectively. Write $`D=\Delta_n^{d}`$ for the common determinant factor, the [product of powers of block determinants](../definitions/grh_det_pow_2.md), and $`\lambda=\prod_{\tau\in\Phi}\det(g_\tau)^{d_\tau}`$. For a family of matrices $`u`$, denote the [row substitution](../definitions/grh_row_subst.md) $`f\mapsto f(uy)`$ by $`\rho_u`$.

The equality $`\rho_{zg}=\rho_g\circ\rho_z`$ follows from the substitution formula on variables. For $`b\in n'_\tau`$ and a column index $`c\in\mathbb N`$, the composite sends $`y_{(\tau,b),c}`$ to

```math
\sum_{a\in n_\tau}z_\tau(b,a)\sum_{v\in n_\tau}g_\tau(a,v)y_{(\tau,v),c}
=\sum_{v\in n_\tau}(z_\tau g_\tau)(b,v)y_{(\tau,v),c}.
```

The equality follows by distributing and exchanging the finite sums and using the entry formula for matrix multiplication. Both maps fix the coefficients in $`R`$, so agreement on the variables gives equality on the whole polynomial ring.

The rank hypothesis says that $`n'`$ [fits](../definitions/grh_fits_ranks.md) $`n`$ for $`\kappa`$. By the [Schur matrix expansion of a basis polynomial after row substitution](grh_sum_schur_smul_nabla_basis.md), for each target index $`i`$ we have

```math
\rho_z(B'_i)=\sum_j S_\kappa(z)_{ij} B_jD,
```

where $`j`$ ranges over the filling families for $`n`$. For the square family $`g`$, the same expansion applies by [reflexivity of the rank-fit condition](grh_fits_ranks_refl.md). The Schur determinant exponents for $`(n,n)`$ are all zero, so the corresponding determinant factor is $`1`$, every determinant being raised to the zeroth power. Thus $`\rho_g(B_j)=\sum_k S_\kappa(g)_{jk}B_k`$, with $`k`$ ranging over the same filling families. Use the fixed row enumeration of $`Y_\tau`$ for both axes of $`g_\tau`$. With the entries of $`g_\tau`$ viewed as constant polynomials, the substitution formula gives $`\rho_g(Y_\tau)=g_\tau Y_\tau`$ entrywise. Since $`\rho_g`$ preserves the determinant polynomial, determinant multiplicativity gives $`\rho_g(\det Y_\tau)=\det(g_\tau Y_\tau)=\det(g_\tau)\det(Y_\tau)`$. This also holds for an empty block, whose determinant is $`1`$. Raising each identity to $`d_\tau`$ and multiplying over $`\tau`$ gives $`\rho_g(D)=\lambda D`$.

Apply $`\rho_g`$ to the expansion for $`\rho_z(B'_i)`$. Since it fixes $`R`$ and preserves sums and products, the composition identity and the two substitution formulas give

```math
\begin{aligned}
\rho_{zg}(B'_i)
&=\sum_j S_\kappa(z)_{ij}\left(\sum_k S_\kappa(g)_{jk}B_k\right)\lambda D\\
&=\sum_k\left(\lambda\sum_j S_\kappa(z)_{ij}S_\kappa(g)_{jk}\right)B_kD.
\end{aligned}
```

The last equality uses distributivity, commutativity, and exchange of the two finite sums. The coefficient of $`B_kD`$ in this expansion is the $`(i,k)`$ entry of $`\lambda\bigl(S_\kappa(z)S_\kappa(g)\bigr)`$. The identity holds for every $`i`$, so the [identification of the Schur matrix from row expansions](grh_schur_eq_of_expansion.md) identifies this matrix with $`S_\kappa(zg)`$.

## Formalization

[Pinned Lean declaration](https://github.com/lsernau/grh-lean/blob/72fead102f663d5c7a407964a13dc0cf9d977207/grh-compact/src/Lib/GLn/SchurModule/SchurMatrix.lean#L168-L170)

```lean
/-- If the sizes fit κ (`FitsRanks`), then S_κ(zg) = ∏_τ det(g_τ)^{d_τ} · S_κ(z) S_κ(g) for z_τ
of size n'_τ×n_τ and g_τ square of size n_τ, with exponents d_τ given by `schurDetExp`. -/
lemma schur_mul_right : schur κ (fun τ ↦ z τ * g τ) =
  (∏ τ, (g τ).det ^ schurDetExp n n' κ τ) • (schur κ z * schur κ g) := schur_eq_of_expansion
  fun _ ↦ by simpa [h, -detPow, -C_mul', mul_sum, mul_left_comm] using sum_comm
```
