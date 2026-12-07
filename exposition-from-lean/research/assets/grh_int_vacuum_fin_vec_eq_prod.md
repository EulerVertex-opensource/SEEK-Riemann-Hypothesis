---
type: lemma
title: "Coordinate factorization of the scaled vacuum on a standard adelic space"
status: draft
source:
  kind: note
depends_on: [grh_vac_elem_apply_eq_prod_line_theta, grh_space_smul_apply]
uses_definitions: [grh_int_vacuum, grh_fin_vec_2, grh_std_space_2, grh_space_is_std, grh_signed_space, grh_vec_at_point, grh_parameters_2, grh_space_2, grh_vacuum_scale, grh_vac_elem, grh_raw_theta, grh_line_theta]
tags: [lean, lean-source-deps, grh-lean, native]
formal:
  system: lean4
  decl: "Parameters.intVacuum_finVec_eq_prod"
  module: "New.Curve.IntegralVacuum"
  repo: "https://github.com/lsernau/grh-lean"
  rev: "72fead102f663d5c7a407964a13dc0cf9d977207"
  file: "New/Curve/IntegralVacuum.lean"
  lines: "69-72"
  statement_hash: "51e935781b04"
  proof_hash: "3ea007683bb1"
---

## Statement

Let $`P`$ be a [parameter record](../definitions/grh_parameters_2.md), consisting of natural numbers $`N_0,d`$ with $`18480\mid N_0`$, $`d`$ prime, $`N_0\mid 2(d+1)`$, and $`N_0\nmid d+1`$. Let $`s\in\mathbb N`$ and use $`E=E(P,s)`$ with its specified CM type and Weil data. Write $`\mathbb A_{E,f}`$ for the finite adele ring of $`E`$. Let $`n`$ be a finite index set, let $`\varepsilon:n\to\mathbb Z^\times`$, and let $`V`$ be a [Hermitian space with a chosen adelic point](../definitions/grh_space_2.md) for $`E`$, $`n`$ and $`\varepsilon`$. Assume $`V`$ is [standard](../definitions/grh_space_is_std.md), so $`\varepsilon(i)=1`$ for every $`i\in n`$ and the distinguished adelic point $`x_V`$ of $`V`$ is the identity matrix.

Write $`I_{\{*\}}`$ for the [standard Hermitian line](../definitions/grh_std_space_2.md), $`c_{\mathrm{vac}}=c_{\mathrm{vac}}(P,s)`$ for the chosen complex [vacuum scaling factor](../definitions/grh_vacuum_scale.md), and $`\varphi^\circ_W`$ for the [vacuum vector](../definitions/grh_vac_elem.md) in a space $`W`$. Vacuum values use the theta-functional evaluation $`f(a)=\theta^{\mathrm{raw}}_W(\varrho_W(a)f)`$, where $`\theta^{\mathrm{raw}}_W`$ is the [raw theta functional](../definitions/grh_raw_theta.md). Write $`\theta^{\mathrm{vac}}_V=c_{\mathrm{vac}}^{|n|}\varphi^\circ_V`$ for the [scaled vacuum](../definitions/grh_int_vacuum.md). For a finite adelic vector $`z`$ on any index set, the [finite-place vector embedding](../definitions/grh_fin_vec_2.md) is $`\lambda_f(z)_j=(0,\alpha z_j)`$, where $`\alpha`$ is the finite idele in the specified Weil data and the infinite component is zero. Then for every $`x:n\to\mathbb A_{E,f}`$,

```math
\theta^{\mathrm{vac}}_V\bigl(\lambda_f(x)\bigr)
=\prod_{i\in n}\left[c_{\mathrm{vac}}\,\varphi^\circ_{I_{\{*\}}}\bigl(\lambda_f(*\mapsto x_i)\bigr)\right].
```

The product over the empty index set is $`1`$.

## Proof

Let $`a=\lambda_f(x)`$. For a space $`W`$ with distinguished adelic matrix $`x_W`$, the [adelic coordinates](../definitions/grh_vec_at_point.md) $`y\mapsto x_W^{-1}y`$ send a rational vector $`y`$ to $`x_W^{-1}`$ times the componentwise diagonal adelic image of $`y`$. The matrix for $`V`$ is the identity because $`V`$ is standard. The matrix for the [signed diagonal space](../definitions/grh_signed_space.md) $`I_\varepsilon`$ is also the identity: it is diagonal, with entry $`1`$ at each $`i`$ because $`\varepsilon(i)=1`$, again because $`V`$ is standard. Thus the two coordinate maps agree on every rational vector. The hypothesis of [the factorization of the vacuum in the theta realization](grh_vac_elem_apply_eq_prod_line_theta.md) is satisfied, and this lemma gives

```math
\varphi^\circ_V(a)=\prod_{i\in n}\theta^{\mathrm{line}}_1(a_i),
```

where $`\theta^{\mathrm{line}}_c`$ is the [theta value on a signed line](../definitions/grh_line_theta.md). For each $`i`$, the adelic point of $`I_{\{*\}}`$ and that of the signed line of sign $`1`$ are both the identity. Their coordinate maps therefore both send a rational vector to its componentwise diagonal adelic image. Apply the same lemma on the singleton index set to the vector $`b_i=\lambda_f(*\mapsto x_i)`$. Its sole coordinate is $`(0,\alpha x_i)=a_i`$, so the singleton product gives $`\varphi^\circ_{I_{\{*\}}}(b_i)=\theta^{\mathrm{line}}_1(a_i)`$.

By the definition of $`\theta^{\mathrm{vac}}_V`$ and [the rule for scalar multiplication under theta evaluation](grh_space_smul_apply.md), the left-hand side is $`c_{\mathrm{vac}}^{|n|}\varphi^\circ_V(a)`$. Substituting both vacuum identities yields

```math
c_{\mathrm{vac}}^{|n|}\varphi^\circ_V(a)
=\left(\prod_{i\in n}c_{\mathrm{vac}}\right)\left(\prod_{i\in n}\varphi^\circ_{I_{\{*\}}}(b_i)\right)
=\prod_{i\in n}\left[c_{\mathrm{vac}}\,\varphi^\circ_{I_{\{*\}}}(b_i)\right].
```

Here the product of the constant $`c_{\mathrm{vac}}`$ has $`|n|`$ factors, and commutativity of complex multiplication permits combining the products factor by factor. The calculation includes $`n=\varnothing`$, when the power has exponent zero and the products are empty.

## Formalization

[Pinned Lean declaration](https://github.com/lsernau/grh-lean/blob/72fead102f663d5c7a407964a13dc0cf9d977207/grh-compact/src/New/Curve/IntegralVacuum.lean#L69-L72)

```lean
/-- For a standard space V, the value of the scaled vacuum θ° at a finite adelic point is the
product, over its coordinates, of κ₀ times the value of the rank-one vacuum. -/
lemma Parameters.intVacuum_finVec_eq_prod {x} : intVacuum V (finVec x) = ∏ i,
  P.vacuumScale s * (stdSpace _ Unit).vacElem (finVec fun _ ↦ x i) := by
  simp [intVacuum, Space.vacElem_apply_eq_prod_lineTheta, Space.IsStd.signs_eq_one V,
    Space.IsStd.point_eq_one, finVec, signedSpace, Space.vecAtPoint]
```
