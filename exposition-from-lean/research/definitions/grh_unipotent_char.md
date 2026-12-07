---
type: definition
title: "Unipotent character of a filling datum"
status: draft
depends_on: [grh_g_idele, grh_filling_g_fin, grh_self_dual_char, grh_simple_root_sum, grh_cm_type_2, grh_shape_2, grh_filling_2, grh_bessel_index, grh_bessel_frame]
tags: [lean, lean-source-deps, grh-lean, native]
formal:
  system: lean4
  decl: "Filling.unipotentChar"
  module: "New.Filling.Setup"
  repo: "https://github.com/lsernau/grh-lean"
  rev: "72fead102f663d5c7a407964a13dc0cf9d977207"
  file: "New/Filling/Setup.lean"
  lines: "391-391"
  statement_hash: "0b9f03db1377"
  proof_hash: "fa2b03d28478"
uses_definitions: []
---

## Statement

The unipotent character $`\chi_S`$ of a filling $`S`$ sends an element $`u`$ of the finite adelic group $`G^{\mathrm{lat}}_f`$ to the value of the self-dual additive character $`\psi_f(-\,\cdot/\varpi)`$ at $`\sigma_T(u)/g`$, where $`\sigma_T(u)`$ is the sum of the entries of $`u`$ just above the diagonal in the frame block.

**Definition.** Let $`E`$ be a [CM number field with a chosen complex embedding for each infinite place](grh_cm_type_2.md) (so it is a number field), let $`\mathfrak{s}`$ be a [shape](grh_shape_2.md), and let $`S`$ be a [filling datum](grh_filling_2.md) over $`E`$ of shape $`\mathfrak s`$. Write $`\mathbb{A}_f = \mathbb{A}_{E,f}`$ for the finite adeles of $`E`$. Let $`G^{\mathrm{lat}}_f`$ be the [finite adelic unitary group in lattice coordinates](grh_filling_g_fin.md), the unitary group of the form with middle Gram matrix $`T=T^{\mathrm{lat}}_{S,\mathbb A_f}`$. This is a subgroup of $`\mathrm{GL}_{I_{\mathrm{Bessel}}}(\mathbb{A}_f)`$, where $`I_{\mathrm{Bessel}}`$ is the [Bessel index set](grh_bessel_index.md) $`\{0,\ldots,\varrho-1\} \sqcup (\text{middle index}) \sqcup \{0,\ldots,\varrho-1\}`$. We write $`\chi_S`$ for the function $`G^{\mathrm{lat}}_f \to \mathbb{C}`$ given by

```math
\chi_S(u) \;=\; \psi_S\!\left(g^{-1}\cdot \sigma_T(u)\right)
```

where:

- $`\psi_S`$ is the [self-dual additive character](grh_self_dual_char.md) $`\mathbb{A}_f \to \mathbb{C}`$ with $`\psi_S(x) = \psi_f(-\varpi^{-1}x)`$. Here $`\psi_f : \mathbb{A}_f \to S^1`$ is the standard additive character of $`\mathbb{A}_f`$, composed with the inclusion $`S^1 \subset \mathbb{C}`$. The constant $`-\varpi^{-1}`$ is the image in $`\mathbb{A}_f`$ of the element $`-\varpi^{-1}\in E`$, where $`\varpi\in\mathcal O_E`$ is the element of $`S`$. Thus $`\psi_S`$ is $`\psi_f`$ precomposed with multiplication by $`-\varpi^{-1}`$: $`\psi_S(x) = \psi_f((-\varpi^{-1})\,x)`$.
- $`g\in \mathbb{A}_f^\times`$ is the [diagonal image](grh_g_idele.md) in $`\mathbb{A}_f^\times`$ of the nonzero element $`g = g_0 g_1 \in E`$, with $`g_0,g_1`$ the two level primes of $`S`$. Its inverse is taken in the unit group and then viewed in $`\mathbb{A}_f`$ for the multiplication.
- $`\sigma_T(u) \in \mathbb{A}_f`$ is the [sum of the superdiagonal frame entries](grh_simple_root_sum.md)

```math
\sigma_T(u) \;=\; \sum_{a=0}^{\varrho-1} u_{\,f_{\mathfrak s}(a),\,f_{\mathfrak s}(a+1)},
```

where $`u_{i,j}`$ is the $`(i,j)`$ matrix entry of $`u`$ viewed as an invertible $`I_{\mathrm{Bessel}}\times I_{\mathrm{Bessel}}`$ matrix over $`\mathbb{A}_f`$. The index map $`f_{\mathfrak s}: \{0,\ldots,\varrho\}\to I_{\mathrm{Bessel}}`$ is the [Bessel frame](grh_bessel_frame.md), with $`(f_{\mathfrak s}(0),\ldots,f_{\mathfrak s}(\varrho))=(e_1,\ldots,e_\varrho,z)`$: it sends $`a<\varrho`$ to the index $`a`$ of the first block and $`\varrho`$ to $`z`$.

So, with the stated conventions, $`\chi_S(u) = \psi_f\!\big(-\sigma_T(u)/(g\varpi)\big)`$.

The codomain is $`\mathbb{C}`$.

## Formalization

[Pinned Lean declaration](https://github.com/lsernau/grh-lean/blob/72fead102f663d5c7a407964a13dc0cf9d977207/grh-compact/src/New/Filling/Setup.lean#L391-L391)

```lean
def unipotentChar (u : S.GFin) := S.selfDualChar (S.gIdele⁻¹ * simpleRootSum u)
```
