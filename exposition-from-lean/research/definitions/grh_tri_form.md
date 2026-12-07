---
type: definition
title: "Space of automorphic forms at a triangle node"
status: draft
depends_on: [grh_grid_space, grh_type_kernel, grh_grid_param, grh_grid_index, grh_grid_signs, grh_grid_block_equiv, grh_row_parameter, grh_data_w, grh_ds_kernel, grh_formal_degree, grh_ds_coeff]
tags: [lean, lean-source-deps, grh-lean, native]
formal:
  system: lean4
  decl: "Data.TriForm"
  module: "New.Exchange.TriangleArrows"
  repo: "https://github.com/lsernau/grh-lean"
  rev: "72fead102f663d5c7a407964a13dc0cf9d977207"
  file: "New/Exchange/TriangleArrows.lean"
  lines: "52-52"
  statement_hash: "6bcd4a0338d4"
  proof_hash: "3be6c548774b"
uses_definitions: [grh_space_form, grh_haar_u]
---

## Statement

Let $`P`$ be a parameter datum, let $`D`$ be admissible data for $`P`$, let $`z\in\{\mathrm{false},\mathrm{true}\}`$, and let $`i,n\in\mathbb N`$. Write $`E`$ for the CM field of $`D`$ and $`\Phi`$ for its set of infinite places. At triangle position $`(i,n)`$, use the framed Hermitian space $`V=V^{(i)}_z(0,n)`$ at the [grid node](grh_grid_space.md) $`(0,n)`$, with grid offset $`i`$. Its finite basis index set is the [index set](grh_grid_index.md) $`I=I_z(0,n)`$ and its sign function is the [grid sign function](grh_grid_signs.md) $`\epsilon^{i}_{z,0,n}\colon I\to\{+1,-1\}`$.

For each $`v\in\Phi`$, let $`\ell_v=l^{i}_{z,0,n}(v)\colon I\to\mathbb Z`$ be the [doubled Harish–Chandra parameter](grh_grid_param.md), and put $`\lambda_v=\ell_v/2`$. In the coordinates of the [block numbering](grh_grid_block_equiv.md) $`\beta_{z,0,n}`$, put $`\delta=0`$ for $`z=\mathrm{false}`$ and $`\delta=1`$ for $`z=\mathrm{true}`$, and put $`t=5r`$, where $`r`$ is the row rank of $`D`$. There are $`r+\delta`$ base indices and $`n`$ added blocks of size $`\max(t-\delta,0)`$. Before the final shift, the entry at base index $`a`$ is $`2\,l^{\mathrm{row}}_v(a)`$, with $`l^{\mathrm{row}}_v`$ the [row parameter](grh_row_parameter.md). The entry at position $`b`$ of added block $`q`$ is $`t-1-2(w_{q+1+i}(v)+\delta)-2b`$, where $`w`$ is the [weight at an infinite place](grh_data_w.md). All indices are zero-based, and these entry formulas are evaluated in $`\mathbb Z`$. The final shift adds $`1`$ to every entry if $`z=\mathrm{true}`$, subtracts $`1`$ from every entry if $`z=\mathrm{false}`$ and $`n`$ is odd, and leaves the entries as given if $`z=\mathrm{false}`$ and $`n`$ is even.

Set $`G_\infty=\prod_{v\in\Phi}U(\mathrm{diag}\epsilon^{i}_{z,0,n})`$ and $`G=G_\infty\times G_f(E,I)`$, where $`G_f(E,I)`$ is the finite adelic unitary group for the identity form. The [type kernel](grh_type_kernel.md) $`e\colon G_\infty\to\mathbb C`$ is

```math
e(x)=\prod_{v\in\Phi}e_{\lambda_v}(x_v)=\prod_{v\in\Phi}\left(\deg_{\lambda_v}\,\overline{\psi_{\lambda_v}(x_v)}\right),
```

with the [discrete-series kernel](grh_ds_kernel.md) $`e_{\lambda_v}`$, the [formal degree](grh_formal_degree.md) $`\deg_{\lambda_v}`$ and the [normalized coefficient](grh_ds_coeff.md) $`\psi_{\lambda_v}`$.

We write $`\mathcal F^{\triangle}_{z,i,n}=\mathcal A(V,e)`$ for the [space of automorphic forms of type](grh_space_form.md) $`e`$ on the framed Hermitian space $`V`$ above. Its elements are continuous functions $`F\colon G\to\mathbb C`$ satisfying the following conditions. For every $`g\in G`$ and $`\gamma\in\Gamma_V`$, one has $`F(\gamma g)=F(g)`$, where $`\Gamma_V`$ is the image in $`G`$ of the rational unitary group under the embedding determined by the frame of $`V`$. There exists an open subgroup $`K\le G_f(E,I)`$ such that $`F(g(1,k))=F(g)`$ for every $`g\in G`$ and $`k\in K`$. There also exists $`C\in\mathbb R`$ such that $`\lVert F(g)\rVert\le C`$ for every $`g\in G`$.

Let $`\mu_\infty`$ be the product over $`v\in\Phi`$ of the [Cayley-chart Haar measures](grh_haar_u.md) on the unitary factors of $`G_\infty`$. If $`e`$ is integrable with respect to $`\mu_\infty`$, then $`F`$ must satisfy the right-convolution identity

```math
\int_{G_\infty} e(h)F\bigl(g(h,1)\bigr)\,d\mu_\infty(h)=F(g)\qquad(g\in G).
```

The vector space operations are pointwise.


## Formalization

[Pinned Lean declaration](https://github.com/lsernau/grh-lean/blob/72fead102f663d5c7a407964a13dc0cf9d977207/grh-compact/src/New/Exchange/TriangleArrows.lean#L52-L52)

```lean
/-- The space of forms on the hermitian space at position (i, n) of the triangle whose type has
the doubled parameter `Data.gridParam` z i 0 n. -/
abbrev TriForm := (D.gridSpace i ..).Form (typeKernel (D.gridParam z i 0 n) _)
```
