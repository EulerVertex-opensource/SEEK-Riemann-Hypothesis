---
type: lemma
title: "The finite multiplier has l-adic absolute value 1 on the integral-above-l subgroup"
status: draft
source:
  kind: note
depends_on: [grh_norm_map_chi_fin, grh_v_det_saturating_elem]
uses_definitions: [grh_weil_data, grh_fin_multiplier, grh_gl_multiplier, grh_local_level, grh_chi_fin, grh_saturating_elem, grh_sat, grh_padic_field, grh_gf_at_place]
tags: [lean, lean-source-deps, grh-lean, native]
formal:
  system: lean4
  decl: "Parameters.norm_finMultiplier_eq_one"
  module: "New.Seesaw.IntegralAway"
  repo: "https://github.com/lsernau/grh-lean"
  rev: "72fead102f663d5c7a407964a13dc0cf9d977207"
  file: "New/Seesaw/IntegralAway.lean"
  lines: "29-32"
  statement_hash: "bf890861edd3"
  proof_hash: "bd8a521263bc"
---

## Statement

Let $`E`$ be a CM number field with a CM type and a [Weil datum](../definitions/grh_weil_data.md) $`\mathcal W_E`$. Let $`\ell`$ be a prime, $`\iota\colon\mathbb C\to\mathbb C_\ell`$ a ring homomorphism, and $`n`$ a finite index set (possibly empty). Let $`g\in G_f(E,n)`$ lie in the level subgroup $`K_\ell`$ integral above $`\ell`$. That is, for every finite place $`w`$ of $`E`$ with $`\ell\in\mathfrak p_w`$, the component $`g_w`$ lies in $`\mathrm{GL}_n(\mathcal O_w)`$. Then the real number $`\|\iota(\Delta_f(g))\|`$, the norm taken in $`\mathbb C_\ell`$, equals $`1`$. Here $`\Delta_f(g)=\Delta_{\mathrm{GL}}(g_0)=\chi_f(\det u_{g_0})`$, where $`\Delta_f`$ is the [finite multiplier](../definitions/grh_fin_multiplier.md), $`\Delta_{\mathrm{GL}}`$ is the [finite adelic multiplier of an invertible matrix](../definitions/grh_gl_multiplier.md), $`\chi_f`$ is the [normalized finite idele character](../definitions/grh_chi_fin.md), $`g_0`$ is the underlying invertible matrix of $`g`$, and $`u_{g_0}`$ is its [chosen saturating matrix](../definitions/grh_saturating_elem.md).

## Proof

Let $`u=u_{g_0}`$, a unit of $`\mathrm{GL}_n(\mathbb A_{E,f})`$ that [saturates](../definitions/grh_sat.md) $`g_0`$ relative to the matrices with entries in $`\widehat{\mathcal O}_E`$. Put $`x=\det u\in\mathbb A_{E,f}^\times`$. By the definitions of $`\Delta_f`$ and $`\Delta_{\mathrm{GL}}`$, $`\Delta_f(g)=\chi_f(x)`$.

Step 1. By the $`\ell`$-adic [norm of the finite idele character](grh_norm_map_chi_fin.md), $`\|\iota(\chi_f(x))\|=\prod_{v\mid\infty}\|\hat\sigma_v(x)\|`$ in $`\mathbb R`$, where $`\sigma_v=\iota\circ\overline{\Phi}_v\colon E\to\mathbb C_\ell`$ is the weight embedding at $`v`$ and $`\hat\sigma_v`$ is its extension to the finite adeles. It suffices to show each factor is $`1`$.

Step 2. Fix $`v`$. The field $`\mathbb C_\ell`$ is an ultrametric, characteristic-zero [normed field](../definitions/grh_padic_field.md) over $`\mathbb Q_\ell`$. Apply the equality of norms under the adelic extension to $`\sigma_v`$ with $`y=1`$. Since $`\hat\sigma_v`$ is a ring homomorphism, it sends $`1`$ to $`1`$, and $`\|1\|=1`$. So $`\|\hat\sigma_v(x)\|=1`$ is equivalent to $`v_w(x_w)=v_w(1)=1`$, where $`w=w_{\sigma_v}`$ is the finite place induced by $`\sigma_v`$ and $`v_w`$ is the valuation of $`E_w`$.

Step 3. Since the rational prime belongs to the prime ideal induced by the embedding, $`\ell\in\mathfrak p_w`$. The definition of the [local level subgroup](../definitions/grh_local_level.md) $`K_S`$ with $`S=\{w:\ell\in\mathfrak p_w\}`$ and the default local subgroups $`K_w=\mathrm{GL}_n(\mathcal O_w)`$ then gives $`X:=g_w\in K_w=\mathrm{GL}_n(\mathcal O_w)`$, the integral general linear group.

Step 4. By the entrywise description of the integral general linear group, all entries of the matrix $`X`$ lie in $`\mathcal O_w`$. By the entrywise criterion for membership in a matrix subring, $`X\in\mathrm M_n(\mathcal O_w)`$. Hence $`1`$ saturates $`X`$ relative to $`\mathrm M_n(\mathcal O_w)`$: directly, $`1`$ and $`X\cdot 1`$ are integral, and $`1^{-1}=1\cdot 1+0\cdot X`$.

Step 5. By definition of the component at $`w`$, the entrywise $`w`$-component of $`g_0`$ is $`X`$. Apply [the determinant valuation of a saturating matrix](grh_v_det_saturating_elem.md) with $`b=g_0`$, $`x=X`$ and $`y=1`$. Then $`v_w((\det u)_w)=v_w(\det 1)=v_w(1)=1`$, so the condition in Step 2 holds for $`x=\det u`$. If $`n`$ is empty, $`\det u=1`$ and the same argument applies.

Step 6. Every factor in Step 1 equals $`1`$, so the finite product is $`1`$. Hence $`\|\iota(\Delta_f(g))\|=1`$.

## Formalization

[Pinned Lean declaration](https://github.com/lsernau/grh-lean/blob/72fead102f663d5c7a407964a13dc0cf9d977207/grh-compact/src/New/Seesaw/IntegralAway.lean#L29-L32)

```lean
lemma Parameters.norm_finMultiplier_eq_one [WeilData E] (hg : g ∈ integralAbove n l) : ‖ι
  (finMultiplier g)‖ = 1 := by simp_all (maxDischargeDepth := 4) [finMultiplier, glMultiplier,
  WeilData.norm_map_chiFin, localLevel, Gf.atPlace, (norm_adeleExtension_eq_iff _ 1).2,
  Sat.v_det_saturatingElem rfl ∘ .of_mem, mem_subring_matrix_iff, mem_intGL]
```
