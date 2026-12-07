---
type: definition
title: "Congruence subgroup at the chosen finite places"
status: draft
depends_on: [grh_level_of_2, grh_data_chosen, grh_parameters_2, grh_data_2, grh_pi_g_bar]
tags: [lean, lean-source-deps, grh-lean, grh-batch1]
formal:
  system: lean4
  decl: "Data.chosenLevel"
  module: "New.Data.ChosenPlaceLevels"
  repo: "https://github.com/lsernau/grh-lean"
  rev: "72fead102f663d5c7a407964a13dc0cf9d977207"
  file: "New/Data/ChosenPlaceLevels.lean"
  lines: "44-44"
  statement_hash: "7f04a40bfc75"
  proof_hash: "70bf8f60df03"
uses_definitions: []
---

## Statement

For a [parameter record](grh_parameters_2.md) $`P`$, an [admissible datum](grh_data_2.md) $`D`$ for $`P`$, and a finite index set $`n`$, the subgroup $`K_{\mathrm{chosen}}`$ of $`G_f(E,n)`$ consists of the elements of $`K_f(E,n)`$ whose image under every chosen-place reduction homomorphism is the identity.

Let $`E`$ be the field of $`D`$ and define the tagged index set
```math
I=\coprod_{i\in\{0,1\}}\{w\in\Sigma_f:\overline{\pi_G}\in\mathfrak p_w\ \text{and}\ g_i\in\mathfrak p_w\}.
```
Here $`\Sigma_f`$ is the set of finite places of $`E`$, $`\mathfrak p_w`$ is the prime ideal of $`w`$, $`\overline{\pi_G}\in\mathcal O_E`$ is the [complex conjugate of the image](grh_pi_g_bar.md) of $`\pi_G`$, and the level prime $`g_i`$ of $`D`$ is viewed in $`\mathcal O_E`$. For $`x=(i,w)\in I`$, let $`c(x)=w`$, so that $`c`$ is the [projection from indexed chosen places to finite places](grh_data_chosen.md). Write $`k_w`$ for the residue field at $`w`$ and let
```math
\rho:K_f(E,n)\longrightarrow\prod_{x\in I}\mathrm{GL}_n(k_{c(x)}),
\qquad
\rho(h)_x=\mathrm{red}_{c(x)}(h),
```
where $`\mathrm{red}_w`$ is the reduction modulo $`w`$. Thus $`\rho`$ is precisely the simultaneous reduction $`\mathrm{red}_{\mathbf w}`$ at the family $`\mathbf w=(c(x))_{x\in I}`$. With $`\iota:K_f(E,n)\hookrightarrow G_f(E,n)`$ the subgroup inclusion, we write $`K_{\mathrm{chosen}}`$ for
```math
K_{\mathrm{chosen}}
=\iota\bigl(\rho^{-1}(\{1\})\bigr)
=\{\iota(h):h\in K_f(E,n),\ \forall x\in I,\ \rho(h)_x=1\}.
```
In the notation of [congruence level subgroups](grh_level_of_2.md), this is $`K(\mathbf w,\{1\})`$. Here $`\{1\}`$ is the trivial subgroup of the product group; each coordinate identity is the identity matrix indexed by $`n`$. The index set retains its tags even if the same finite place occurs for both values of $`i`$. No nonemptiness assumption on $`n`$ is imposed.


## Formalization

[Pinned Lean declaration](https://github.com/lsernau/grh-lean/blob/72fead102f663d5c7a407964a13dc0cf9d977207/grh-compact/src/New/Data/ChosenPlaceLevels.lean#L44-L44)

```lean
abbrev chosenLevel := levelOf (n := n) D.chosen ⊥
```
