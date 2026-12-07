---
type: lemma
title: "Factorization of the vacuum in the theta realization"
status: draft
source:
  kind: note
depends_on: [grh_theta_vac_elem_eq_prod_line_theta]
uses_definitions: [grh_vec_at_point, grh_signed_space, grh_vac_elem, grh_line_theta, grh_space_rat_vectors, grh_weil_data, grh_space_2, grh_std_form_2, grh_raw_theta]
tags: [lean, lean-source-deps, grh-lean, native]
formal:
  system: lean4
  decl: "Space.vacElem_apply_eq_prod_lineTheta"
  module: "Lib.Weil.DualPair.PairSumNegation"
  repo: "https://github.com/lsernau/grh-lean"
  rev: "72fead102f663d5c7a407964a13dc0cf9d977207"
  file: "Lib/Weil/DualPair/PairSumNegation.lean"
  lines: "144-146"
  statement_hash: "c86b95dde1e3"
  proof_hash: "23d66a0f39e4"
---

## Statement

Let $`E`$ be a CM number field with a chosen complex embedding inducing each infinite place and with a fixed [Weil datum](../definitions/grh_weil_data.md) $`\mathcal W_E`$. Write $`\mathbb A_E`$ for its adele ring and $`\iota:E\to\mathbb A_E`$ for the diagonal embedding. Let $`I`$ be a finite index set, let $`s:I\to\mathbb Z^\times=\{1,-1\}`$, and let $`V`$ be a [Hermitian space with a chosen adelic point](../definitions/grh_space_2.md) over $`E`$ with signs $`s`$. Thus $`V`$ consists of a matrix $`J_V`$ over $`E`$ and an adelic frame $`P_V\in\mathrm{GL}_I(\mathbb A_E)`$ satisfying $`P_V^*\iota(J_V)P_V=J_{s,\mathbb A}`$, where the [standard form](../definitions/grh_std_form_2.md) $`J_{s,\mathbb A}`$ is $`\mathrm{diag}(s)`$ at each infinite place and the identity at the finite places. Let $`I_s`$ be the [signed diagonal space](../definitions/grh_signed_space.md) and write $`a_U(y)=P_U^{-1}\iota(y)`$ for the rational vector at the frame of $`U`$, with $`\iota`$ applied coordinatewise.

Assume that $`a_V(y)=a_{I_s}(y)`$ for every $`y\in E^I`$. Let $`\varphi^\circ_V`$ be the [vacuum element](../definitions/grh_vac_elem.md) of $`\mathcal S(V)`$, evaluated in the theta realization by $`\varphi^\circ_V(x)=\theta^{\mathrm{raw}}_V(\varrho_V(x)\varphi^\circ_V)`$, where $`\theta^{\mathrm{raw}}_V`$ is the [raw theta functional](../definitions/grh_raw_theta.md). For a sign $`c`$ and an adele $`a`$, $`\theta^{\mathrm{line}}_c(a)`$ is the [value](../definitions/grh_line_theta.md) of the chosen theta functional for the standard signed line of sign $`c`$ on its vacuum translated by the Heisenberg operator at $`a`$. Then for every $`x=(x_i)_{i\in I}\in\mathbb A_E^I`$,
```math
\varphi^\circ_V(x)=\prod_{i\in I}\theta^{\mathrm{line}}_{s(i)}(x_i).
```
The product is $`1`$ when $`I`$ is empty.

## Proof

The hypothesis gives $`R_{I_s}\subseteq R_V`$, so the factorization of the translated vacuum theta value applies with $`g=1`$ and gives $`\theta_V(\varrho_V(x)\varphi^\circ_V)=\prod_{i\in I}\theta^{\mathrm{line}}_{s(i)}(x_i)`$, where $`\theta_V`$ is the [theta functional](../definitions/grh_space_theta.md). Since $`\theta_V=\theta^{\mathrm{raw}}_V\circ\varrho_V(0)`$ and $`\varrho_V(0)`$ is the identity, the left-hand side is $`\theta^{\mathrm{raw}}_V(\varrho_V(x)\varphi^\circ_V)=\varphi^\circ_V(x)`$.

## Formalization

[Pinned Lean declaration](https://github.com/lsernau/grh-lean/blob/72fead102f663d5c7a407964a13dc0cf9d977207/grh-compact/src/Lib/Weil/DualPair/PairSumNegation.lean#L144-L146)

```lean
lemma Space.vacElem_apply_eq_prod_lineTheta (h : ∀ y, V.vecAtPoint y =
  (signedSpace E s).vecAtPoint y) x : V.vacElem x = ∏ i,
  lineTheta (s i) (x i) := by simp_all [← V.theta_vacElem_eq_prod_lineTheta (g := 1), ratVectors]
```
