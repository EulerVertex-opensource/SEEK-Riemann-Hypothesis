---
type: definition
title: "Endpoint branching period of the two grid lift chains"
status: draft
depends_on: [grh_grid_datum, grh_end_chain, grh_class_integral, grh_end_level, grh_end_pairing, grh_end_block_point, grh_grid_index, grh_grid_modulus, grh_grid_space, grh_type_kernel, grh_grid_param, grh_grid_signs, grh_end_to_alg_form, grh_end_kernel, grh_jet_scale, grh_end_datum, grh_vacuum_datum, grh_vacuum_scale, grh_end_weight_data, grh_end_branching, grh_grid_diag_equiv, grh_flip_scalar, grh_node_level]
tags: [lean, lean-source-deps, grh-lean, native]
formal:
  system: lean4
  decl: "Data.endPeriod"
  module: "New.Exchange.GridMove"
  repo: "https://github.com/lsernau/grh-lean"
  rev: "72fead102f663d5c7a407964a13dc0cf9d977207"
  file: "New/Exchange/GridMove.lean"
  lines: "234-235"
  statement_hash: "755b7fe5f1ec"
  proof_hash: "b4249a5d3c60"
uses_definitions: []
---

## Statement

Fix parameters $`P`$, admissible data $`D`$ for $`P`$, and an $`m`$-fold twist $`\vartheta`$ of $`D`$, where $`m`$ is the number of theta lifts of $`D`$ and $`E`$ is the CM field of $`D`$. The Boolean labels $`0`$ and $`1`$ denote the grids $`V`$ and $`Z`$, respectively. Let $`I_{z,j}=I_z(j,m)`$ be the [index set](grh_grid_index.md) of the grid node $`(z,j,m)`$ and let $`G_{z,j}`$ be the finite adelic unitary group of the identity matrix on $`I_{z,j}`$. Put $`\mathfrak m=\mathfrak m_\vartheta`$, the [grid modulus](grh_grid_modulus.md) of $`\vartheta`$. An edge tuple $`S`$ assigns to every ordered pair of nodes $`(p,q)`$ a matrix over $`\mathcal O_E/\mathfrak m`$ with rows indexed by the basis of $`q`$ and columns indexed by the basis of $`p`$. The nodes range over all of $`\{0,1\}\times\mathbb N\times\mathbb N`$. Let $`\Lambda\in(\mathbb C^{\mathcal S_\vartheta})^{*}`$ be a [complex-linear functional](grh_grid_datum.md) on the space of all complex-valued functions of these tuples.

For each Boolean $`z`$, let $`y_z\in\mathcal A(V_z(0,m),e_{-l^{0}_{z,0,m},\,\epsilon^{0}_{z,0,m}})`$ be a form on the offset-zero [space at the grid node](grh_grid_space.md) $`(z,0,m)`$ whose type is the [product kernel](grh_type_kernel.md) built from the negated [doubled Harish–Chandra parameter](grh_grid_param.md) $`l^{0}_{z,0,m}`$ and the [signs](grh_grid_signs.md) $`\epsilon^{0}_{z,0,m}`$. This type kernel is the product over the infinite places of the discrete-series kernels for the indicated signs and negated doubled parameters. A form of this type is an automorphic complex-valued function on the corresponding adelic group, is bounded, and is fixed by real convolution with the type kernel if that kernel is integrable.

For each $`S`$ and $`z`$, start with the [algebraic form attached](grh_end_to_alg_form.md) to $`y_z`$, $`\phi_{y_z}`$, and apply the successive theta lifts for $`j=0,\ldots,m-1`$. At step $`j`$ use the [kernel](grh_end_kernel.md) $`k^{\mathrm{end}}_{z,j}`$, of scale $`\mathrm{per}_P`$ (the [Taylor expansion scale](grh_jet_scale.md) at the exponent $`s`$ of $`D`$) at the [level](grh_end_level.md) $`K^{\mathrm{end}}_{z,j}`$, with the [datum](grh_end_datum.md) $`d^{\mathrm{end}}_{z,j}(S)`$. This datum is constructed by forming the [vacuum datum](grh_vacuum_datum.md) $`\Psi\otimes\varphi^\circ`$ with $`\Psi`$ the indicator of the entry of $`S`$ on the edge from $`(z,j,m)`$ to $`(z,j+1,m)`$, and multiplying by $`c_{\mathrm{vac}}^{|I_{z,j+1}|\,|I_{z,j}|}`$, where $`c_{\mathrm{vac}}`$ is the [vacuum scaling factor](grh_vacuum_scale.md) at the exponent $`s`$. Write $`c_{S,z}`$ for the underlying function of the resulting algebraic form $`\Theta^{S,\mathrm{end}}_{z,m}(y_z)`$, the [chain of end lifts](grh_end_chain.md). It maps $`G_{z,m}`$ to complex coordinate vectors indexed by families of the chosen standard fillings for the endpoint weight $`\kappa^{\mathrm{end}}_z`$ from the [end weight data](grh_end_weight_data.md).

Let $`B=B^{\mathrm{end}}`$ be the chosen integer [branching matrix](grh_end_branching.md), with rows indexed by the $`V`$ coordinates and columns by the $`Z`$ coordinates. For $`h\in G_{0,m}`$, form the [endpoint block embedding](grh_end_block_point.md) $`\mathrm{diag}(h,u_\vartheta^{m})`$ by taking the block diagonal sum of $`h`$ and the rank-one element $`\mathsf f_{\mathfrak m}^m`$, then relabelling the indices by the [diagonal bijection](grh_grid_diag_equiv.md) $`\sigma^{\mathrm{diag}}_m`$ to obtain an element of $`G_{1,m}`$. Here the [flip scalar](grh_flip_scalar.md) $`\mathsf f_{\mathfrak m}`$ is the rank-one scalar $`u_\vartheta=\overline u/u`$, where $`u`$ is the product of the chosen idele generator of $`\mathfrak m`$ and the Weil-data idele $`\alpha`$. The integrand is the complex bilinear pairing, namely the [endpoint pairing](grh_end_pairing.md),
```math
f_S(h)=c_{S,0}(h)^{\mathsf T} B\,c_{S,1}\bigl(\mathrm{diag}(h,u_\vartheta^{m})\bigr).
```

Take $`\Gamma=\Gamma_{I_{0,m},f}`$ to be the image in $`G_{0,m}`$ of the identity-form unitary group over $`E`$. Take $`K=K^{\mathrm{end}}_{0,m}`$, the subgroup of the standard integral unitary group whose reduction modulo $`\mathfrak m`$ lies in the [residue level subgroup](grh_node_level.md) $`\bar K_{\vartheta,(0,m,m)}`$. For each $`S`$, put $`H_S=\{k\in K\mid f_S(hk)=f_S(h)\text{ for every }h\in G_{0,m}\}`$. We write $`\mathscr P^{\mathrm{end}}(\Lambda,y)`$ for the endpoint period, the complex number
```math
\mathscr P^{\mathrm{end}}(\Lambda,y)=\Lambda\!\left(S\longmapsto [K:H_S]^{-1}\sum_{C\in\Gamma\backslash G_{0,m}/H_S}^{\mathrm{fin}} \bigl|\Gamma\cap h_C H_S h_C^{-1}\bigr|^{-1} f_S(h_C)\right),
```
where $`h_C`$ is the representative chosen by the double-coset quotient. The index and subgroup cardinality are natural-number counts, with value zero for an infinite count. The inverses are taken in $`\mathbb Q`$ with $`0^{-1}=0`$ and act by scalar multiplication on $`\mathbb C`$. The sum $`\sum^{\mathrm{fin}}`$ is a finitary sum: it is zero when infinitely many summands are nonzero.

## Formalization

[Pinned Lean declaration](https://github.com/lsernau/grh-lean/blob/72fead102f663d5c7a407964a13dc0cf9d977207/grh-compact/src/New/Exchange/GridMove.lean#L234-L235)

```lean
/-- Λ applied to S ↦ the class integral over U(V_{m,m}) of `Data.endPairing` of the two chains of
lifts `Data.endChain`, in grids V and Z, the second read at `Data.endBlockPoint`. -/
def endPeriod (Λ : GridDatum ϑ) (y : ∀ _, _) := Λ fun S ↦ let c z := (endChain S z _ (y z)).1
  classIntegral stdRatPoints (endLevel ϑ ..) fun h ↦ D.endPairing (c _ h) (c _ (endBlockPoint ϑ h))
```
