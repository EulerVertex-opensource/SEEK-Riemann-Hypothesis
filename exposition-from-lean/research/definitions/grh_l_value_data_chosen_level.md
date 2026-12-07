---
type: definition
title: "Principal congruence subgroup of finite adelic U(1) at the chosen places"
status: draft
depends_on: [grh_level_of_2, grh_l_value_data]
tags: [lean, lean-source-deps, grh-lean, native]
formal:
  system: lean4
  decl: "LValueData.chosenLevel"
  module: "New.Exchange.AlgebraicPartDefs"
  repo: "https://github.com/lsernau/grh-lean"
  rev: "72fead102f663d5c7a407964a13dc0cf9d977207"
  file: "New/Exchange/AlgebraicPartDefs.lean"
  lines: "146-146"
  statement_hash: "675b1ba18892"
  proof_hash: "f8e87bba0203"
uses_definitions: []
---

## Statement

Let $`E`$ be a CM number field equipped with a chosen complex embedding inducing each infinite place, let $`n`$ be a finite index set, and let $`\mathcal X`$ be a [level, jet, and character datum for a definite unitary lift](grh_l_value_data.md) over $`E`$ indexed by $`n`$. Write $`I_{\mathrm{ch}}`$ for the index set of the chosen places of $`\mathcal X`$ and $`w^{\mathrm{ch}}_i`$ for the chosen place at $`i\in I_{\mathrm{ch}}`$. For a finite place $`w`$, let $`E_w`$ be the completion, $`\mathcal O_w`$ its ring of integers, $`\mathfrak m_w`$ its maximal ideal, and $`k_w=\mathcal O_w/\mathfrak m_w`$ its residue field.

Let $`G_f(E,\{*\})=\{g\in\mathbb A_{E,f}^{\times}:\overline g g=1\}`$ be the finite adelic unitary group for the one-point matrix index set $`\{*\}`$, where the bar denotes the involution on the finite adeles induced by CM conjugation. Put $`K_0=G_f(E,\{*\})\cap\prod_{w\text{ finite}}\mathcal O_w^{\times}`$. We write $`K_{\mathrm{chosen}}`$ for the subgroup of $`G_f(E,\{*\})`$ given by

```math
K_{\mathrm{chosen}}=\{g\in K_0 : \forall i\in I_{\mathrm{ch}},\; g_{w^{\mathrm{ch}}_i}\bmod\mathfrak m_{w^{\mathrm{ch}}_i}=1\text{ in }k_{w^{\mathrm{ch}}_i}^{\times}\}.
```

Equivalently, $`K_{\mathrm{chosen}}`$ is the [congruence level subgroup](grh_level_of_2.md) obtained by taking the inverse image of the trivial subgroup under the reduction homomorphism $`K_0\to\prod_{i\in I_{\mathrm{ch}}}k_{w^{\mathrm{ch}}_i}^{\times}`$ and including it into $`G_f(E,\{*\})`$. If $`I_{\mathrm{ch}}`$ is empty, the subgroup is $`K_0`$.


## Formalization

[Pinned Lean declaration](https://github.com/lsernau/grh-lean/blob/72fead102f663d5c7a407964a13dc0cf9d977207/grh-compact/src/New/Exchange/AlgebraicPartDefs.lean#L146-L146)

```lean
/-- The principal level on the finite adelic U(1) at the chosen places indexed by M: integral
elements with reduction 1 at each of these places. -/
noncomputable abbrev LValueData.chosenLevel := levelOf (n := Unit) X.chosenPlace ⊥
```
