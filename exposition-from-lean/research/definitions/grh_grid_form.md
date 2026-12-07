---
type: definition
title: "Automorphic forms of negative doubled parameter at a grid node"
status: draft
depends_on: [grh_grid_space, grh_grid_kernel, grh_grid_index, grh_grid_signs, grh_signed_space, grh_grid_param, grh_kernel_pair, grh_ds_kernel]
tags: [lean, lean-source-deps, grh-lean, native]
formal:
  system: lean4
  decl: "Data.GridForm"
  module: "New.Seesaw.PairTensorData"
  repo: "https://github.com/lsernau/grh-lean"
  rev: "72fead102f663d5c7a407964a13dc0cf9d977207"
  file: "New/Seesaw/PairTensorData.lean"
  lines: "79-79"
  statement_hash: "23949d2f4f54"
  proof_hash: "8eab9d0255f1"
uses_definitions: []
---

## Statement

Let $`P`$ be a parameter record, let $`D`$ be admissible data for $`P`$, and take any $`z\in\{\mathrm{false},\mathrm{true}\}`$ and $`a,b\in\mathbb N`$. Write $`E`$ for the CM field of $`D`$, $`I=I_z(a,b)`$ for the [index set of the grid node](grh_grid_index.md), and $`\epsilon=\epsilon^{0}_{z,a,b}`$ for the [signs at the grid node](grh_grid_signs.md). Let $`S=V_z(a,b)`$ be the [framed Hermitian space at the grid node](grh_grid_space.md), at offset zero. For $`z=\mathrm{false}`$ and $`a=0`$ it is the chosen framed space $`Y_b`$. For $`z=\mathrm{true}`$ and $`a=b=0`$ it is the framed orthogonal sum $`Y_0\oplus\langle1\rangle`$, with its signs identified with $`\epsilon`$ by the [signs at the zero-offset grid node](../assets/grh_grid_signs_zero.md) $`Z_{0,0}`$. At every other node it is the [signed diagonal space](grh_signed_space.md) $`I_\epsilon`$.

Let $`G=G_\infty\times G_f`$, where $`G_\infty=\prod_{w\mid\infty}U(\mathrm{diag}\epsilon)`$ has one complex unitary factor for each infinite place of $`E`$, and $`G_f`$ is the finite adelic unitary group for the identity Hermitian matrix on $`I`$. Write $`\Gamma_S`$ for the rational subgroup of $`S`$ in these adelic coordinates. At each infinite place $`w`$, let $`L_w=l^{0}_{z,a,b}(w)\in\mathbb Z^I`$ be the [doubled parameter at the grid node](grh_grid_param.md). The kernel is the negative member $`k=e^{-}_z(a,b)`$ of the [pair of archimedean kernels at the grid node](grh_grid_kernel.md) (equivalently, the member $`d=\mathrm{true}`$ of the [archimedean kernel pair](grh_kernel_pair.md) $`e^{(d)}_{L,\epsilon}`$, whose local factors are $`e_{l_w^{(d)}/2}`$), namely

```math
k(x)=\prod_{w\mid\infty}e_{-L_w/2}(x_w),\qquad x=(x_w)_w\in G_\infty,
```

where $`e_\lambda`$ is the [discrete-series kernel](grh_ds_kernel.md) with half-parameter $`\lambda`$, so $`e_{-L_w/2}`$ has doubled parameter $`-L_w`$.

We write $`\mathcal F_z(a,b)`$ for the complex vector space of functions $`F:G\to\mathbb C`$ satisfying all of the following, with pointwise addition and scalar multiplication.

- $`F`$ is continuous.
- $`F(\gamma g)=F(g)`$ for every $`\gamma\in\Gamma_S`$ and every $`g\in G`$.
- There exists an open subgroup $`K\le G_f`$ such that $`F(g(1,h))=F(g)`$ for every $`h\in K`$ and every $`g\in G`$.
- There exists $`C\in\mathbb R`$ such that $`\lVert F(g)\rVert\le C`$ for every $`g\in G`$.
- If $`k`$ is integrable with respect to the product $`\mu_\infty`$ of the compact-dual Haar measures on the infinite-place factors, then for every $`g\in G`$,

```math
\int_{G_\infty} k(x)F\bigl(g(x,1)\bigr)\,d\mu_\infty(x)=F(g).
```


## Formalization

[Pinned Lean declaration](https://github.com/lsernau/grh-lean/blob/72fead102f663d5c7a407964a13dc0cf9d977207/grh-compact/src/New/Seesaw/PairTensorData.lean#L79-L79)

```lean
/-- The forms on the unitary group of the node (a, b) of grid z whose type has the doubled
parameter −`Data.gridParam`. -/
abbrev GridForm z a b := (gridSpace ..).Form (D.gridKernel z a b true)
```
