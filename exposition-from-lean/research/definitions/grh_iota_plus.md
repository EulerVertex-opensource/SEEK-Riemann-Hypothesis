---
type: definition
title: "Iterated point descent from the node $(0,m)$"
status: draft
depends_on: [grh_grid_form, grh_point_descent, grh_m_fold_twist, grh_grid_space, grh_grid_kernel, grh_grid_param, grh_mod_descent, grh_grid_char, grh_grid_harmonic, grh_triangle_modulus, grh_grid_index]
tags: [lean, lean-source-deps, grh-lean, native]
formal:
  system: lean4
  decl: "Data.iotaPlus"
  module: "New.Seesaw.PairTensorData"
  repo: "https://github.com/lsernau/grh-lean"
  rev: "72fead102f663d5c7a407964a13dc0cf9d977207"
  file: "New/Seesaw/PairTensorData.lean"
  lines: "154-155"
  statement_hash: "7b2f2a2fe490"
  proof_hash: "9b6c07768293"
uses_definitions: []
---

## Statement

Let $`P`$ be a parameter record, $`D`$ admissible data for $`P`$, and $`\vartheta\in\mathrm{Twist}^{(m)}`$ an $`m`$-fold [twist](grh_m_fold_twist.md), where $`m`$ is the number of theta lifts of $`D`$. For each $`z\in\{\mathrm{false},\mathrm{true}\}`$ and $`j\in\mathbb N`$, let $`\mathcal F_z(0,j)`$ be the [space of forms at the grid node](grh_grid_form.md) $`(z,0,j)`$. This is the complex vector space of forms on the unitary group of the [framed Hermitian space](grh_grid_space.md) $`V_z(0,j)`$, with type kernel the [archimedean kernel](grh_grid_kernel.md) $`e^-_z(0,j)`$, corresponding to the negated [doubled parameter](grh_grid_param.md) $`-l^{0}_{z,0,j}`$.

Write $`\delta_{\vartheta,z,j}:\mathcal F_z(0,j+1)\to\mathcal F_z(0,j)`$ for the [point descent](grh_point_descent.md). This is the [theta descent](grh_mod_descent.md) $`\Theta^{T\to S}_{H,\Psi}`$ from $`T=V_z(0,j+1)`$ to $`S=V_z(0,j)`$, using the type kernels of those nodes, the [grid characters](grh_grid_char.md) $`\mu^{\neg z}_{\vartheta,j,n}`$ for finite index sets $`n`$, and the [grid polynomial](grh_grid_harmonic.md) $`H=P^{\mathrm{grid}}_{0,\mathrm{false},\neg z,j}\bigl((z,0,j),(z,0,j+1)\bigr)`$. Its residue datum $`\Psi`$ is the indicator of the standard block inclusion matrix $`\binom{I}{0}`$ over the residue ring of the [triangle modulus](grh_triangle_modulus.md) $`\mathfrak m^{\triangle}_{z,\vartheta}`$. The descent is multiplied by the order of the general linear group over $`\mathcal O_E/\mathfrak m^{\triangle}_{z,\vartheta}`$ indexed by the [index set](grh_grid_index.md) $`I_z(0,j)`$, viewed as a complex scalar.

For every $`z\in\{\mathrm{false},\mathrm{true}\}`$ and $`b\in\mathbb N`$, we write $`\iota^+_{\vartheta,z,b}:\mathcal F_z(0,m)\to\mathcal F_z(0,b)`$ for the complex-linear map defined by
```math
\iota^+_{\vartheta,z,b}=\begin{cases}
\delta_{\vartheta,z,b}\circ\delta_{\vartheta,z,b+1}\circ\cdots\circ\delta_{\vartheta,z,m-1}, & b< m,\\
\mathrm{id}_{\mathcal F_z(0,m)}, & b=m,\\
0_{\mathcal F_z(0,m)\to\mathcal F_z(0,b)}, & b>m.
\end{cases}
```
In the first case, $`\delta_{\vartheta,z,m-1}`$ acts first and $`\delta_{\vartheta,z,b}`$ acts last.


## Formalization

[Pinned Lean declaration](https://github.com/lsernau/grh-lean/blob/72fead102f663d5c7a407964a13dc0cf9d977207/grh-compact/src/New/Seesaw/PairTensorData.lean#L154-L155)

```lean
/-- The composite of the descents `Data.pointDescent` from node (0, m) to node (0, b) of grid z; the
identity for b = m, zero for b > m. -/
def iotaPlus z b : D.GridForm z 0 D.m →ₗ[ℂ] D.GridForm z 0 b := if b < D.m then pointDescent ϑ .. ∘ₗ
  iotaPlus .. else Pi.single (M := (D.GridForm .. →ₗ[ℂ] D.GridForm z 0 ·)) _ .id b
```
