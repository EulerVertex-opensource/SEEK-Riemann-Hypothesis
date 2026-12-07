---
type: lemma
title: "The finite multiplier is trivial on the standard maximal compact subgroup K_f"
status: draft
source:
  kind: note
depends_on: [grh_mem_kf, grh_v_det_saturating_elem, grh_upsilon_eq_prod_mul_of_v_eq]
uses_definitions: [lib_unitary_group_hermitian_adelic, grh_fin_multiplier, grh_weil_data, grh_gl_multiplier, grh_kf, grh_sat, grh_saturating_elem, grh_chi_fin]
tags: [lean, lean-source-deps, grh-lean, native]
formal:
  system: lean4
  decl: "finMultiplier_eq_one_of_mem"
  module: "Lib.Weil.Construction.FiniteMultiplier"
  repo: "https://github.com/lsernau/grh-lean"
  rev: "72fead102f663d5c7a407964a13dc0cf9d977207"
  file: "Lib/Weil/Construction/FiniteMultiplier.lean"
  lines: "175-176"
  statement_hash: "507ac7003454"
  proof_hash: "922f9c380d24"
---

## Statement

Let $`E`$ be a CM number field with a CM type, let a [Weil datum](../definitions/grh_weil_data.md) $`\mathcal W_E`$ be given, and let $`\iota`$ be a finite index set. Let $`G_f`$ be the finite adelic unitary group $`\{g\in\mathrm{GL}_\iota(\mathbb A_{E,f}) : g^{\mathrm H}g=1\}`$. Let $`K_0=G_f\cap\mathrm{GL}_\iota(\widehat{\mathcal O}_E)`$ be its [integral subgroup](../library/platonov_algebraic_groups/definitions/lib_unitary_group_hermitian_adelic.md), stabilising the standard lattice $`\widehat{\mathcal O}_E^{\,\iota}`$. Let $`\Delta_f\colon G_f\to\mathbb C`$ be the [finite multiplier](../definitions/grh_fin_multiplier.md), $`\Delta_f(g)=\Delta_{\mathrm{GL}}(g)`$, where $`g`$ is viewed as an element of $`\mathrm{GL}_\iota(\mathbb A_{E,f})`$ and $`\Delta_{\mathrm{GL}}`$ is the [multiplier of an invertible finite adelic matrix](../definitions/grh_gl_multiplier.md). Then $`\Delta_f(k)=1`$ for every $`k\in K_0`$.

## Proof

For $`k\in K_0`$, the [entrywise membership criterion](grh_mem_kf.md) for $`K_0`$ shows that every entry of $`k`$ lies in $`\widehat{\mathcal O}_E`$. Thus the identity matrix $`1`$ [saturates](../definitions/grh_sat.md) $`k`$ relative to $`\mathrm{M}_\iota(\widehat{\mathcal O}_E)`$, since $`1`$ and $`k\cdot 1=k`$ have entries in $`\widehat{\mathcal O}_E`$ and $`1^{-1}=1+0\cdot k`$. For every finite place $`w`$ of $`E`$, evaluation of matrix entries at $`w`$ is a ring homomorphism sending $`\widehat{\mathcal O}_E`$ into $`\mathcal O_w`$, so the identity matrix $`1_w\in\mathrm{GL}_\iota(E_w)`$ saturates the $`w`$-component $`k_w`$ relative to $`\mathrm{M}_\iota(\mathcal O_w)`$.

Let $`u_k`$ be the [chosen saturating matrix](../definitions/grh_saturating_elem.md) of $`k`$. Applying the [determinant valuation equality for saturating matrices](grh_v_det_saturating_elem.md) at each finite place $`w`$ with $`x=k_w`$ and $`y=1_w`$ yields

```math
v_w\bigl((\det u_k)_w\bigr)=v_w(\det 1_w)=v_w(1)
```

for every finite place $`w`$. Let $`\widetilde{\det u_k}=(1,\det u_k)`$ and $`\widetilde{1}=(1,1)`$ be the extensions of $`\det u_k`$ and $`1`$ by $`1`$ at every infinite place. By [splitting character values for ideles with matching finite valuations](grh_upsilon_eq_prod_mul_of_v_eq.md) applied to $`\widetilde{\det u_k}`$ and $`1\in\mathbb A_{E,f}^\times`$, since every infinite component of $`\widetilde{\det u_k}`$ is $`1`$, we have $`\upsilon(\widetilde{\det u_k})=\bigl(\prod_{w\mid\infty}1/|1|\bigr)\upsilon(\widetilde{1})=\upsilon(1)=1`$. Likewise, since each finite-place norm $`|a_w|_w`$ is determined by $`v_w(a_w)`$ and every infinite-place factor of $`|\widetilde{\det u_k}|_{\mathbb A}`$ is $`1`$, we have $`|\widetilde{\det u_k}|_{\mathbb A}=|\widetilde{1}|_{\mathbb A}=1`$. By the definitions of $`\Delta_f`$, $`\Delta_{\mathrm{GL}}`$, and the [norm-normalized character of the finite ideles](../definitions/grh_chi_fin.md) $`\chi_f`$, it follows that $`\Delta_f(k)=\Delta_{\mathrm{GL}}(k)=\chi_f(\det u_k)=\upsilon(\widetilde{\det u_k})\bigl(\sqrt{|\widetilde{\det u_k}|_{\mathbb A}}\bigr)^{-1}=1`$.

## Formalization

[Pinned Lean declaration](https://github.com/lsernau/grh-lean/blob/72fead102f663d5c7a407964a13dc0cf9d977207/grh-compact/src/Lib/Weil/Construction/FiniteMultiplier.lean#L175-L176)

```lean
lemma finMultiplier_eq_one_of_mem {k} : k ∈ Kf E ι →
  finMultiplier k = 1 := by simp_all [mem_Kf, finMultiplier, glMultiplier_eq ∘ .of_mem]
```
