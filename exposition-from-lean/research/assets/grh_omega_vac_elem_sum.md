---
type: lemma
title: "Finite coset expansion of the Weil action on the vacuum"
status: draft
source:
  kind: note
depends_on: [grh_omega_vac_elem, grh_map_proj_on, grh_lattice_measure_inter_eq_gl_multiplier, grh_fin_heis_op_fin_heis_op, grh_fin_heis_op_vac_elem, grh_space_omega_u3f1, grh_mul_vec_fin_vec, grh_forall_psi0_mul_eq_one_iff]
uses_definitions: [grh_space_omega, grh_vac_elem, grh_fin_multiplier, grh_std_lattice_2, grh_fin_heis_op, grh_weil_data, grh_space_2, grh_lattice_measure, grh_proj_on, grh_gl_multiplier, grh_semichar, grh_fin_vec_2, grh_space_u3f1, grh_g_mat, grh_trace_one_adele, grh_std_lattice_psi0]
tags: [lean, lean-source-deps, grh-lean, native]
formal:
  system: lean4
  decl: "Space.omega_vacElem_sum"
  module: "Lib.Weil.Construction.Projections"
  repo: "https://github.com/lsernau/grh-lean"
  rev: "72fead102f663d5c7a407964a13dc0cf9d977207"
  file: "Lib/Weil/Construction/Projections.lean"
  lines: "215-220"
  statement_hash: "61cbbb7bc65f"
  proof_hash: "a1b22e0dec9c"
---

## Statement

Let $`E`$ be a CM number field with a chosen complex embedding inducing each infinite place, equipped with [Weil data](../definitions/grh_weil_data.md) $`\mathcal W_E`$. Let $`n`$ be a finite index set and $`s\colon n\to\mathbb Z^\times`$ a sign vector. Let $`V`$ be a [Hermitian space with a chosen adelic point](../definitions/grh_space_2.md) for $`E`$, $`n`$ and $`s`$, so $`V`$ consists of a matrix $`J`$ over $`E`$ and a point $`x\in\mathrm{GL}_n(\mathbb A_E)`$ such that $`x^*J_{\mathbb A_E}x`$ is $`\mathrm{diag}(s)`$ at every infinite place and the identity at the finite places.

For every $`g\in G_f(E,n)=\{g\in\mathrm{GL}_n(\mathbb A_{E,f}):g^*g=I\}`$, put $`\Lambda=\widehat{\mathcal O}_E^{\,n}`$, the [standard lattice](../definitions/grh_std_lattice_2.md) of vectors integral at every finite place, and $`K_g=\Lambda\cap g^{-1}\Lambda`$, using the matrix action on column vectors. Write $`\varphi^\circ_V`$ for the [vacuum vector](../definitions/grh_vac_elem.md), $`\varrho_f`$ for the [finite Heisenberg operator](../definitions/grh_fin_heis_op.md), and $`\Delta_f(g)`$ for the [finite multiplier](../definitions/grh_fin_multiplier.md) of $`g`$, the general linear multiplier of the underlying matrix of $`g`$. For each class $`q\in\Lambda/K_g`$, let $`y_q\in\Lambda`$ be a fixed representative of $`q`$. The following identity holds in the complex Banach space $`\mathcal S(V)`$:

```math
\omega_V(1,g)\varphi^\circ_V
=\frac{\Delta_f(g)}{|\Delta_f(g)|^2}\,\sum_{q\in\Lambda/K_g}\varrho_f(g y_q)\varphi^\circ_V.
```

Here $`\omega_V`$ is the [adelic Weil representation](../definitions/grh_space_omega.md) and $`1`$ is the identity of the archimedean unitary group. The quotient is finite, the summands are independent of the chosen representatives, and the denominator is nonzero under the stated hypotheses.

## Proof

Let $`\mu_f`$ be the [additive Haar measure](../definitions/grh_lattice_measure.md) on the finite adelic vector space, normalized by $`\mu_f(\Lambda)=1`$. Write $`W_h=\omega_V(1,h)`$ for a finite adelic unitary element $`h`$. Since $`\omega_V`$ is a representation, $`W_{g^{-1}}=W_g^{-1}`$. Let $`P=P^{\Sigma_f}_V`$ be the [finite-place averaging operator](../definitions/grh_proj_on.md) for the set $`\Sigma_f`$ of all finite places, and set $`u=W_{g^{-1}}\varphi^\circ_V`$. The [recovery of the Weil translate of the vacuum from the full projection](grh_omega_vac_elem.md) gives

```math
W_g \varphi^\circ_V=\Delta_f(g)\,W_g P u.
```

The conjugation closure of the set of all finite places is itself, and its adelic idempotent is $`1`$. Thus the [formula for a continuous linear map applied to the finite Heisenberg projection](grh_map_proj_on.md), applied to the continuous complex-linear map $`W_g`$, expresses $`W_g P u`$ as the integral over $`\Lambda`$ of $`y\mapsto W_g\varrho_f(y)u`$. To establish the covariance of $`\varrho_f`$ under $`W_g`$, recall from the definition of the [finite Heisenberg operator](../definitions/grh_fin_heis_op.md) that $`\varrho_f(y)=\mathrm{sc}(y)\,\varrho_V(\lambda_f(y))`$, where $`\mathrm{sc}`$ is the [semicharacter](../definitions/grh_semichar.md), $`\lambda_f`$ is the [scaled finite-adelic embedding](../definitions/grh_fin_vec_2.md), and $`\varrho_V`$ is the [adelic Heisenberg operator](../definitions/grh_space_u3f1.md). Since $`W_g=\omega_V(1,g)`$ is complex-linear and [the adelic Weil representation intertwines the Heisenberg operators](grh_space_omega_u3f1.md), applied to $`(1,g)\in G(E,s)`$ and $`\lambda_f(y)\in\mathbb A_E^n`$, we have $`W_g\varrho_V(\lambda_f(y))f=\varrho_V((1,g)\lambda_f(y))W_g f`$ for every $`f\in\mathcal S(V)`$, where $`(1,g)`$ acts via its [underlying adelic matrix](../definitions/grh_g_mat.md), whose finite component is $`g`$. By [adelic matrix multiplication on embedded finite adelic vectors](grh_mul_vec_fin_vec.md), $`(1,g)\lambda_f(y)=\lambda_f(gy)`$. Moreover, since $`g\in G_f(E,n)`$ satisfies $`g^*g=I`$, we have $`(gy)^*(gy)=y^*(g^*g)y=y^*y`$, so $`\sum_{i\in n}\overline{(gy)_i}(gy)_i=\sum_{i\in n}\overline{y_i}y_i`$ and hence $`\mathrm{sc}(gy)=\mathrm{sc}(y)`$ by definition of $`\mathrm{sc}`$. Combining these identities gives the finite Heisenberg covariance relation

```math
W_g\varrho_f(y)f=\mathrm{sc}(y)\,W_g\varrho_V(\lambda_f(y))f=\mathrm{sc}(gy)\,\varrho_V(\lambda_f(gy))W_g f=\varrho_f(gy)W_g f
```

for all $`y\in\mathbb A_{E,f}^n`$ and $`f\in\mathcal S(V)`$. Setting $`f=u`$ and using $`W_g u=\varphi^\circ_V`$ yields

```math
W_g\varrho_f(y)u=\varrho_f(gy)\varphi^\circ_V=:F(y).
```

To check constancy on cosets, take $`d\in K_g`$. Then $`gd\in\Lambda`$, so, since the [standard lattice fixes the vacuum under the finite Heisenberg operators](grh_fin_heis_op_vac_elem.md), $`\varrho_f(gd)\varphi^\circ_V=\varphi^\circ_V`$. Covariance yields $`W_g\varrho_f(d)u=\varphi^\circ_V=W_g u`$. Applying $`W_{g^{-1}}`$ gives $`\varrho_f(d)u=u`$. For $`y\in\Lambda`$, the [composition law for finite adelic Heisenberg operators](grh_fin_heis_op_fin_heis_op.md) gives

```math
\varrho_f(y)\varrho_f(d)u=\psi_0\!\left(\overline{c_0}\sum_{i\in n}\overline{d_i}y_i\right)\varrho_f(y+d)u,
```

where $`c_0`$ is the [finite adele of the trace-one algebraic integer](../definitions/grh_trace_one_adele.md) and $`\psi_0`$ is the [additive character attached to the Weil data](../definitions/grh_std_lattice_psi0.md). Because $`(1-j^{-1})/2`$ is integral over $`\mathbb Z`$ by the [Weil data](../definitions/grh_weil_data.md), $`c_0`$ lies in $`\widehat{\mathcal O}_E`$. Since CM conjugation preserves $`\widehat{\mathcal O}_E`$ and $`y,d\in\Lambda=\widehat{\mathcal O}_E^{\,n}`$, the argument $`\overline{c_0}\sum_{i\in n}\overline{d_i}y_i`$ belongs to $`\widehat{\mathcal O}_E`$. By [self-duality of the integral finite adeles under the Weil character](grh_forall_psi0_mul_eq_one_iff.md) applied with the test element $`1\in\widehat{\mathcal O}_E`$, the character $`\psi_0`$ equals $`1`$ on $`\widehat{\mathcal O}_E`$, so $`\varrho_f(y+d)u=\varrho_f(y)\varrho_f(d)u`$. Therefore

```math
F(y+d)=W_g\varrho_f(y+d)u
=W_g\varrho_f(y)\varrho_f(d)u
=W_g\varrho_f(y)u=F(y).
```

The subgroup $`g^{-1}\Lambda`$ is open because $`\Lambda`$ is open and multiplication by the fixed matrix $`g`$ on the finite adelic vector space is continuous. Hence the cosets of $`K_g`$ are open in the compact group $`\Lambda`$. They form a disjoint open cover, so there are finitely many of them. By translation invariance each coset has measure $`\mu_f(K_g)`$. In particular $`\mu_f(K_g)=1/[\Lambda:K_g]>0`$. The integrand on $`\Lambda`$ is therefore a finite-valued function constant on measurable cosets, so it is Bochner integrable there. Integrating on each coset, as in the integral of a coset-constant function over a compact subgroup, gives

```math
W_g P u=\mu_f(K_g)\sum_{q\in\Lambda/K_g}\varrho_f(g y_q)\varphi^\circ_V.
```

Finally, the [Haar volume of the standard lattice intersected with its inverse image](grh_lattice_measure_inter_eq_gl_multiplier.md), applied to the underlying invertible matrix of $`g`$, gives $`\mu_f(K_g)=(|\Delta_f(g)|^2)^{-1}`$, since $`\Delta_f(g)`$ is the [multiplier](../definitions/grh_gl_multiplier.md) $`\Delta_{\mathrm{GL}}`$ of that matrix. Positivity of $`\mu_f(K_g)`$ rules out $`\Delta_f(g)=0`$, because of the convention $`0^{-1}=0`$. Substituting the measure formula into the expression for $`W_g \varphi^\circ_V`$ and viewing the real measure factor as a complex scalar gives the stated coefficient $`\Delta_f(g)/|\Delta_f(g)|^2`$.

## Formalization

[Pinned Lean declaration](https://github.com/lsernau/grh-lean/blob/72fead102f663d5c7a407964a13dc0cf9d977207/grh-compact/src/Lib/Weil/Construction/Projections.lean#L215-L220)

```lean
/-- For g in G_f, ω(g)vac equals Δ_f(g)|Δ_f(g)|⁻² times the sum of ϱ_f(gy)vac over coset
representatives y of Ô^n ∩ g⁻¹Ô^n in Ô^n, where ϱ_f = `Space.finHeisOp`. -/
lemma omega_vacElem_sum : V.ω g V.vacElem = (finMultiplier g / ‖finMultiplier g‖ ^ 2) • ∑ᶠ q :
  _ ⧸ ((stdLattice E n).comap g.1.1.mulVecLin).addSubgroupOf (stdLattice E n), V.finHeisOp (g *ᵥ
  q.out.1) V.vacElem := by erw [omega_vacElem, map_projOn, setIntegral_eq_finsum (L := (stdLattice E
  n).comap g.1.1.mulVecLin) isCompact_stdLattice (isOpen_stdLattice.preimage (by continuity))
  (add_left_surjective · |>.forall.2 _), latticeMeasure_inter_eq_glMultiplier] <;> simp_all
  [finMultiplier, division_def, ← Complex.coe_smul]
```
