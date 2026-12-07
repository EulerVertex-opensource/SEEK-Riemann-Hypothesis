---
type: lemma
title: "Multiplication by the cyclotomic order makes the finite idele integral"
status: draft
source:
  kind: note
depends_on: [grh_rel_different_gen_dvd_n1, grh_rel_different_gen_ne_zero]
uses_definitions: [grh_parameters_n1, grh_parameters_alpha, grh_parameters_e, grh_parameters_2, grh_rel_different_gen, grh_af]
tags: [lean, lean-source-deps, grh-lean, native]
formal:
  system: lean4
  decl: "Parameters.N₁_mul_α_mem"
  module: "New.Data.WeilDataOfE"
  repo: "https://github.com/lsernau/grh-lean"
  rev: "72fead102f663d5c7a407964a13dc0cf9d977207"
  file: "New/Data/WeilDataOfE.lean"
  lines: "219-220"
  statement_hash: "3d401175965a"
  proof_hash: "3cb41f4f1b29"
---

## Statement

Let $`P`$ be a [parameter record](../definitions/grh_parameters_2.md), consisting of natural numbers $`N_0,d`$ satisfying $`18480\mid N_0`$, with $`d`$ prime, $`N_0\mid 2(d+1)`$, and $`N_0\nmid d+1`$. For every $`s\in\mathbb N`$, set $`c=\lfloor\log_3 s\rfloor+5`$ for $`s\ge 1`$ and $`c=5`$ for $`s=0`$, and put $`N_1=N_0\,3^c2^s`$, the [cyclotomic order](../definitions/grh_parameters_n1.md). Let $`K=\mathbb Q(i\sqrt d)`$ and let $`E=E(P,s)`$ be the $`N_1`$-th [cyclotomic extension](../definitions/grh_parameters_e.md) of $`K`$ with its chosen primitive $`N_1`$-th root of unity $`\zeta`$. Write $`\delta=\delta_{E/K}=\Phi_{N_1}'(\zeta)\in\mathcal O_E`$ for the [relative different generator](../definitions/grh_rel_different_gen.md), where $`\Phi_{N_1}`$ is the $`N_1`$-th cyclotomic polynomial, and let $`c_0\in\mathcal O_E`$ be the image of $`(1+i\sqrt d)/2`$. Let $`\alpha\in\mathbb A_{E,f}^{\times}`$ be the [finite idele](../definitions/grh_parameters_alpha.md) whose component at the finite place corresponding to a nonzero prime ideal $`\mathfrak p_w\subset\mathcal O_E`$ is $`\delta^{-1}`$ if $`c_0\in\mathfrak p_w`$ and $`1`$ otherwise. Then $`N_1\alpha`$, viewed as an element of the finite adele ring $`\mathbb A_{E,f}`$ with $`N_1`$ embedded diagonally, is integral at every finite place of $`E`$.

## Proof

Fix $`P`$ and $`s`$. Since $`\delta_{E/K}`$ [divides the cyclotomic order](grh_rel_different_gen_dvd_n1.md), there is a $`b\in\mathcal O_E`$ with $`N_1=\delta b`$ in $`\mathcal O_E`$, where $`N_1`$ denotes its natural-number image. By [nonvanishing of the relative different generator](grh_rel_different_gen_ne_zero.md), the image of $`\delta`$ in $`E`$ is nonzero. For a finite place $`w`$, write $`x_w`$ for the image of $`x\in E`$ in the completion $`E_w`$. The field embedding $`E\to E_w`$ preserves the divisibility identity and gives $`\delta_w\ne 0`$.

If $`c_0\in\mathfrak p_w`$, the defining idempotent has component $`1`$ at $`w`$, so the component of $`N_1\alpha`$ is $`(N_1)_w\delta_w^{-1}=b_w`$. If $`c_0\notin\mathfrak p_w`$, the idempotent has component $`0`$, so the component is $`(N_1)_w`$. The completion map sends $`\mathcal O_E`$ into the local ring of integers $`\mathcal O_{E_w}`$ because the valuation at $`w`$ comes from the localization of $`\mathcal O_E`$ at $`\mathfrak p_w`$ and extends to $`E_w`$. Thus both $`b_w`$ and $`(N_1)_w`$ lie in $`\mathcal O_{E_w}`$. Since $`w`$ was arbitrary, $`N_1\alpha`$ belongs to the intersection of the inverse images of these local rings under the component maps $`a\mapsto a_w`$. This intersection is the subring $`\widehat{\mathcal O}_E`$.


## Formalization

[Pinned Lean declaration](https://github.com/lsernau/grh-lean/blob/72fead102f663d5c7a407964a13dc0cf9d977207/grh-compact/src/New/Data/WeilDataOfE.lean#L219-L220)

```lean
lemma Parameters.N₁_mul_α_mem : P.N₁ s * (P.α s).1 ∈ Ô _ := by simp_all [field, apply_ite,
  ite_apply, by simpa using congr(($((@relDifferentGen_dvd_N₁ P s).choose_spec).val : 𝔸f (P.E s)))]
```
