---
type: definition
title: "The entrywise jet map for the Schur matrix"
status: draft
depends_on: [lib_fischer_pairing, grh_std_tableau, grh_is_std_tableau_set, grh_schur_2, grh_nabla_basis, grh_tableau_poly]
tags: [lean, lean-source-deps, grh-lean, native]
formal:
  system: lean4
  decl: "schurJet"
  module: "Lib.Weil.Construction.DataProduct"
  repo: "https://github.com/lsernau/grh-lean"
  rev: "72fead102f663d5c7a407964a13dc0cf9d977207"
  file: "Lib/Weil/Construction/DataProduct.lean"
  lines: "47-48"
  statement_hash: "792e4762679a"
  proof_hash: "11253a59034f"
uses_definitions: [grh_row_pos, grh_formalization_conventions]
---

## Statement

Let $`n,n',\Phi`$ be finite types, let $`R`$ be a commutative ring, and let $`\kappa\colon\Phi\to\mathbb N\to\mathbb N`$. For $`m=n`$ or $`m=n'`$, write $`W_m=\prod_{\tau\in\Phi}\mathcal T^{\mathrm{std}}(m,|m|,\kappa(\tau))`$, a product of sets of [chosen standard tableaux](grh_std_tableau.md). Each factor consists of the fillings belonging to the set chosen by Hilbert's $`\varepsilon`$-operator for the condition of being a [standard tableau set](grh_is_std_tableau_set.md) with the indicated row type, rank, and multiplicity function, using item 21 of the [total-function conventions](grh_formalization_conventions.md).

Put $`I=\Phi\times(n'\times n)`$ and $`A=R[z_u\mid u\in I]`$. For each $`\tau\in\Phi`$, let $`Z_\tau`$ be the matrix with entries $`Z_\tau(b,c)=z_{(\tau,b,c)}`$ for $`b\in n'`$ and $`c\in n`$. Let $`P=S_\kappa(Z)\in\mathrm{Mat}_{W_{n'}\times W_n}(A)`$ be the [Schur matrix](grh_schur_2.md) of the family $`Z`$.

The entries of $`P`$ are defined as follows. For $`j\in W_n`$, let $`B_j(y)=b_j^{A,n,\kappa}`$ be the [blockwise product of tableau minors](grh_nabla_basis.md) over $`A`$, the product over $`\tau`$ of the [tableau minor products](grh_tableau_poly.md) for $`j_\tau`$ in the row block $`\tau`$. Its variables are $`y_{(\tau,c),\ell}`$ for $`c\in n`$ and $`\ell\in\mathbb N`$. Define $`B'_i(y')`$ for $`i\in W_{n'}`$ using $`n'`$ in place of $`n`$. Set $`e_\tau=\kappa(\tau)(|n|)`$ when $`|n|<|n'|`$ and $`e_\tau=0`$ otherwise. Let $`D(y)`$ be the product over $`\tau`$ of the determinant using all rows of block $`\tau`$, with row $`r`$ in position $`q`$ precisely when $`\mathrm{num}_\tau(r)=q`$ for the [fixed row numbering](grh_row_pos.md) used in $`S_\kappa(Z)`$, and the first $`|n|`$ columns, raised to $`e_\tau`$. Let $`L\colon A^{W_n}\to A[y]`$ send $`(a_j)_j`$ to $`\sum_{j\in W_n}a_j B_j(y)D(y)`$. For each $`i\in W_{n'}`$, form $`B'_i(Zy)`$ by substituting $`\sum_{c\in n}z_{(\tau,b,c)}y_{(\tau,c),\ell}`$ for every $`y'_{(\tau,b),\ell}`$. Write $`s_L`$ for the preimage selector used in $`S_\kappa(Z)`$ over $`A`$, including its chosen value outside the image of $`L`$. Thus $`L(s_L(p))=p`$ for $`p`$ in the image of $`L`$, and $`P_{ij}`$ is the $`j`$-th coordinate of $`s_L(B'_i(Zy))`$.

We write $`\mathcal J_\kappa`$ for the entrywise jet map of the Schur matrix: it is the $`R`$-linear map from $`R[[z_u\mid u\in I]]`$ to $`\mathrm{Mat}_{W_{n'}\times W_n}(R)`$ given, for every formal power series $`F`$, every $`i\in W_{n'}`$, and every $`j\in W_n`$, by the [factorial-weighted pairing](../library/bargmann_hilbert_space_analytic/definitions/lib_fischer_pairing.md)

```math
\bigl(\mathcal J_\kappa(F)\bigr)_{ij}
=\sum_{d\in\mathrm{supp}(P_{ij})}
\left(\prod_{u\in I}d(u)!\right)[z^d]P_{ij}\,[z^d]F.
```

Here $`d\colon I\to\mathbb N`$ is a multi-index, $`[z^d]`$ extracts a coefficient, and the factorial product is viewed in $`R`$. The sum is finite because it runs over the monomials with nonzero coefficient in the polynomial $`P_{ij}`$.

## Formalization

[Pinned Lean declaration](https://github.com/lsernau/grh-lean/blob/72fead102f663d5c7a407964a13dc0cf9d977207/grh-compact/src/Lib/Weil/Construction/DataProduct.lean#L47-L48)

```lean
/-- The linear map sending a power series F in matrix variables z_τ to the matrix of its jets
along the entries of the Schur matrix S_κ(z) (`schur`). -/
def schurJet {Φ R} [Fintype Φ] [CommRing R] κ := (.mapMatrixLinear R ∘ₗ (jet R).flip).flip
  (schur κ fun τ : Φ ↦ .of fun (b : n') (c : n) ↦ X (τ, b, c))
```
