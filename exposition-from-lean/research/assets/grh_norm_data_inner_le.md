---
type: lemma
title: "Bounding the diagonal Weil pairing by its finite-adelic values"
status: draft
source:
  kind: note
depends_on: [grh_data_inner_eq_quot_mean, grh_apply_vec_at_point_add]
uses_definitions: [grh_fin_vec_2, grh_data_inner, grh_fin_coord, grh_vec_at_point, grh_space_is_std, grh_parameters_2, grh_parameters_e, grh_parameters_alpha, grh_raw_theta, grh_space_rat_vectors]
tags: [lean, lean-source-deps, grh-lean, native]
formal:
  system: lean4
  decl: "Parameters.norm_dataInner_le"
  module: "New.Curve.IntegralVacuum"
  repo: "https://github.com/lsernau/grh-lean"
  rev: "72fead102f663d5c7a407964a13dc0cf9d977207"
  file: "New/Curve/IntegralVacuum.lean"
  lines: "90-95"
  statement_hash: "de33ab3c5530"
  proof_hash: "5ded3b372bfd"
---

## Statement

Let $`P=(N_0,d)`$ be a [parameter record](../definitions/grh_parameters_2.md), a pair of natural numbers with $`18480\mid N_0`$, $`d`$ prime, $`N_0\mid 2(d+1)`$, and $`N_0\nmid d+1`$. Let $`s\in\mathbb N`$ and let $`E=E(P,s)`$ be the [cyclotomic extension](../definitions/grh_parameters_e.md) of $`\mathbb Q(i\sqrt d)`$ of order $`N_1(P,s)`$, with its prescribed CM type and Weil data. Write $`\mathbb A_E`$ and $`\mathbb A_{E,f}`$ for its adeles and finite adeles, and let $`\alpha=\alpha(P,s)\in\mathbb A_{E,f}^{\times}`$ be the [finite idele](../definitions/grh_parameters_alpha.md) in the Weil data.

Let $`n`$ be a finite index set, let $`\varepsilon:n\to\mathbb Z^{\times}`$, and let $`V`$ be a space of signs $`\varepsilon`$ over $`E`$ that is [standard](../definitions/grh_space_is_std.md), so that every sign is $`1`$ and the adelic frame $`x_V`$ is the identity. Let $`f\in\mathcal S(V)`$ and $`M\in\mathbb R`$. In pointwise expressions, $`f(y)`$ denotes the theta evaluation $`\theta^{\mathrm{raw}}_V(\varrho(y)f)`$ at $`y\in\mathbb A_E^n`$, where $`\theta^{\mathrm{raw}}_V`$ is the [raw theta functional](../definitions/grh_raw_theta.md). Write $`\langle\cdot,\cdot\rangle_V`$ for the model's [bounded sesquilinear form](../definitions/grh_data_inner.md), conjugate-linear in its first argument. If

```math
\bigl|f((0,\alpha x_i)_{i\in n})\bigr|\le M
\qquad\text{for every }x\in\mathbb A_{E,f}^n,
```

then $`\bigl|\langle f,f\rangle_V\bigr|\le M^2`$.

## Proof

Write $`\mathbb A_{E,\infty}=\prod_{w\mid\infty}\mathbb C`$, and let $`\iota_\infty:E\to\mathbb A_{E,\infty}`$ and $`\iota_f:E\to\mathbb A_{E,f}`$ be the two components of the diagonal adelic embedding. The hypothesis at $`x=0`$ gives $`M\ge 0`$.

First take an adelic vector $`y=((\iota_\infty(a_i),b_i))_{i\in n}`$ with $`a\in E^n`$ and $`b\in\mathbb A_{E,f}^n`$. Because the frame of $`V`$ is the identity, the [adelic coordinates](../definitions/grh_vec_at_point.md) $`x_V^{-1}(-a)`$ are the coordinatewise diagonal adelic image of $`-a`$. Thus, with $`x_i=\alpha^{-1}(b_i-\iota_f(a_i))`$, we have

```math
y+x_V^{-1}(-a)
= ((0,b_i-\iota_f(a_i)))_{i\in n}
= ((0,\alpha x_i))_{i\in n}.
```

By [the quasi-periodicity of theta functions under rational translations](grh_apply_vec_at_point_add.md), $`f(y)`$ equals $`f(y+x_V^{-1}(-a))`$ multiplied by the Heisenberg factor $`\beta(x_V^{-1}(-a),y)`$. This factor has modulus one, so the hypothesis yields $`|f(y)|\le M`$.

The vectors of this form are dense in $`\mathbb A_E^n`$. Indeed, the density of the diagonal embedding at the infinite places gives density of $`\iota_\infty(E)`$ in the full archimedean product, since $`E`$ is totally complex. In each coordinate the finite component $`b_i`$ is unrestricted. Hence every nonempty basic open set of the adelic product meets these vectors by choosing the archimedean and finite components independently in each coordinate. The evaluation $`y\mapsto f(y)`$ is continuous. Consequently $`\{y:|f(y)|\le M\}`$ is closed, and the bound holds on all of $`\mathbb A_E^n`$.

For every $`y`$ we now have $`|f(y)\overline{f(y)}|=|f(y)|^2\le M^2`$, using $`0\le |f(y)|\le M`$. By [the expression of the data inner product as an adelic quotient mean](grh_data_inner_eq_quot_mean.md), $`\langle f,f\rangle_V`$ is the quotient mean of $`y\mapsto f(y)\overline{f(y)}`$ by the subgroup $`R_V`$ of [rational vectors](../definitions/grh_space_rat_vectors.md). The quotient $`\mathbb A_E^n/R_V`$ is compact. Applying the norm bound for the quotient mean to the uniform bound $`M^2`$ gives the claimed inequality.

## Formalization

[Pinned Lean declaration](https://github.com/lsernau/grh-lean/blob/72fead102f663d5c7a407964a13dc0cf9d977207/grh-compact/src/New/Curve/IntegralVacuum.lean#L90-L95)

```lean
lemma Parameters.norm_dataInner_le {f M} (h : ∀ x, ‖f (finVec x)‖ ≤ M) : ‖V.dataInner f f‖ ≤
  M ^ 2 := V.dataInner_eq_quotMean .. ▸ norm_quotMean_le _ (isClosed_property (.piMap fun _ ↦
  denseRange_Φ.prodMap denseRange_id) (by apply isClosed_le <;> fun_prop) fun p ↦ by
  grw [← h (finCoord fun i ↦ (0, (-p i).1 + (p i).2)), ← V.apply_vecAtPoint_add _ (-p · |>.1)]
  simp [Space.vecAtPoint, Space.IsStd.point_eq_one, finVec.eq_unfold, Pi.add_def, Prod.add_def, sq,
    Pi.zero_def])
```
