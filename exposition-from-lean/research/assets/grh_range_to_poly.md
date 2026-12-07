---
type: lemma
title: "The polynomial map has image equal to the prescribed nabla module over the complex numbers"
status: draft
source:
  kind: note
depends_on: [grh_weyl_gram_pos_def, grh_sum_coords_nabla_basis, grh_span_nabla_basis]
uses_definitions: [grh_to_poly, grh_nabla_fam, grh_diagram_weight, grh_nabla_2, grh_nabla_basis, grh_nabla_combination, grh_std_tableau, grh_tableau_poly, grh_weyl_gram, grh_weyl_index_fam]
tags: [lean, lean-source-deps, grh-lean, grh-batch1, restored-from-nodes]
formal:
  system: lean4
  decl: "range_toPoly"
  module: "Lib.GLn.SchurModule.Gram"
  repo: "https://github.com/lsernau/grh-lean"
  rev: "72fead102f663d5c7a407964a13dc0cf9d977207"
  file: "Lib/GLn/SchurModule/Gram.lean"
  lines: "184-185"
  statement_hash: "9e159e166613"
  proof_hash: "d3676839b606"
---

## Statement

Let $`\Phi`$ be a finite type, let $`n`$ be a family of finite types indexed by $`\Phi`$, and let $`\kappa:\Phi\to\mathbb N\to\mathbb N`$ be arbitrary. Write $`r_\tau=|n(\tau)|`$ and let

```math
I=I^{\mathrm{Weyl}}_{\mathrm{fam}}(n,\kappa)
 =\prod_{\tau\in\Phi}\mathcal T^{\mathrm{std}}(n(\tau),r_\tau,\kappa(\tau)).
```

For $`i\in I`$, put $`b_i=b^{\mathrm{Weyl}}(\mathbb C,n,\kappa,i)`$, the product over $`\tau\in\Phi`$ of the corresponding tableau polynomials, with row labels embedded by $`a\mapsto(\tau,a)`$. Let $`G`$ be the integer matrix $`G_{\mathrm{Weyl}}(n,\kappa)`$ viewed as a complex matrix. The complex-linear map $`T=\mathrm{poly}(n,\kappa)`$ on the coefficient space $`\mathbb C^I`$ is

```math
T(\xi)=\sum_{i\in I}\left(\sum_{j\in I}G_{ij}\xi_j\right)b_i.
```

Then, as submodules of the ambient matrix-polynomial space,

```math
\mathrm{im}T=\nabla^{\mathrm{fam}}(\mathbb C,n,\kappa).
```

Here the right-hand side is the Borel semi-invariant submodule $`\nabla(\mathbb C,\pi,\lambda)`$, where $`\pi`$ sends a row label $`(\tau,a)`$ to $`\tau`$ and the finitely supported weight is

```math
\lambda=\sum_{\tau\in\Phi}\sum_{0\le h<r_\tau}\kappa(\tau,h)\sum_{0\le a<h}\delta_{(\tau,a)}.
```

Equivalently, this submodule is the complex linear span of the polynomials $`b_i`$, as shown below. There is no rank-fitting hypothesis and no nonemptiness hypothesis on $`\Phi`$ or the types $`n(\tau)`$.

## Proof

Let $`S=\bigsqcup_{\tau\in\Phi}n(\tau)`$ and $`P=\mathbb C[X_{s,c}\mid s\in S,\,c\in\mathbb N]`$. By [Definition A.34](../definitions/grh_to_poly.md), each chosen tableau set in the product defining $`I`$ is finite. Since $`\Phi`$ is finite, $`I`$ is finite. Define $`B\colon\mathbb C^I\to P`$ and $`A\colon\mathbb C^I\to\mathbb C^I`$ by

```math
B(\eta)=\sum_{i\in I}\eta_i b_i,\qquad A(\xi)=G\xi.
```

The map $`B`$ is the linear combination map $`L_{\mathbb C}`$ of [Definition A.34](../definitions/grh_to_poly.md). It uses the same families of chosen tableaux and sends the $`i`$th coordinate vector to the minor product $`b_i`$. The displayed formula for $`T`$ gives $`T=B\circ A`$.

By the lemma [Positive definiteness of the complex Weyl Gram matrix](grh_weyl_gram_pos_def.md), the entrywise complexification $`G`$ of the integer Weyl Gram matrix on $`I`$ is positive definite. If $`A\xi=0`$ and $`\xi\ne0`$, then $`0<\xi^*G\xi=0`$, a contradiction. Thus $`A`$ is injective. As an injective endomorphism of the finite-dimensional space $`\mathbb C^I`$, it is surjective.

For every $`\xi`$, $`T(\xi)=B(A\xi)`$ belongs to $`\mathrm{im}B`$. Conversely, if $`p=B(\eta)`$, choose $`\xi`$ with $`A\xi=\eta`$. Then $`T(\xi)=p`$. Hence

```math
\mathrm{im}T=\mathrm{im}B.
```

By the definition [Blockwise product of tableau minors](../definitions/grh_nabla_basis.md), each height-$`h`$ minor of $`b_i`$ in block $`\tau`$ uses rows of colour $`\tau`$ and the first $`h`$ columns. Under the Borel substitution of [Definition A.32](../definitions/grh_nabla_fam.md), for $`c<h`$ the new column $`c`$ is the sum of the original columns $`d\le c`$ with coefficients $`\beta_{\tau,d,c}`$. Thus the matrix of the minor is multiplied on the right by the leading $`h\times h`$ block of the upper triangular matrix $`\beta_\tau`$, and the determinant acquires the factor $`\prod_{0\le d<h}\beta_{\tau,d,d}`$. This factor is $`1`$ for $`h=0`$. Multiplying over the $`\kappa(\tau,h)`$ minors of each height $`h<r_\tau`$ and over all blocks gives the character of weight $`\lambda`$, since the exponent at $`(\tau,d)`$ is

```math
\sum_{d<h<r_\tau}\kappa(\tau,h)=\lambda(\tau,d).
```

Thus every $`b_i`$ belongs to $`\nabla^{\mathrm{fam}}(\mathbb C,n,\kappa)`$, and linearity gives $`\mathrm{im}B\subseteq\nabla^{\mathrm{fam}}(\mathbb C,n,\kappa)`$.

Conversely, let $`p\in\nabla^{\mathrm{fam}}(\mathbb C,n,\kappa)`$. Apply the lemma [Chosen tableau minor products span the Borel semi-invariant module](grh_span_nabla_basis.md) with $`R=\mathbb C`$ and the same $`\Phi,n,\kappa`$. Its module $`\nabla_{R,n,\kappa}`$ is the family semi-invariant module of [Definition A.32](../definitions/grh_nabla_fam.md) for the row projection and diagram weight above. Its linear combination map $`\mathbf b^{\mathbb C,n,\kappa}`$ is $`L_{\mathbb C}=B`$, so the lemma gives $`p\in\mathrm{im}B`$.

Combining the two image equalities gives

```math
\mathrm{im}T=\mathrm{im}B=\nabla^{\mathrm{fam}}(\mathbb C,n,\kappa).
```

Since $`I`$ is finite, $`\mathrm{im}B`$ is the complex span of the $`b_i`$. The argument also covers the zero-dimensional coefficient space when $`I=\varnothing`$ and uses the empty-product convention for empty row sets or an empty $`\Phi`$.

## Formalization

[Pinned Lean declaration](https://github.com/lsernau/grh-lean/blob/72fead102f663d5c7a407964a13dc0cf9d977207/grh-compact/src/Lib/GLn/SchurModule/Gram.lean#L184-L185)

```lean
lemma range_toPoly : (toPoly n κ).range = nablaFam ℂ n κ :=
  ((toLinearEquiv' _ weylGram_posDef.isUnit.invertible).range_comp _).trans span_nablaBasis
```
