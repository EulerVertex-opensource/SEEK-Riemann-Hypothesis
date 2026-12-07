---
type: lemma
title: "The end level is contained in the principal congruence subgroup"
status: draft
source:
  kind: note
depends_on: [grh_mem_principal_level_iff, grh_grid_modulus_one_ideal]
uses_definitions: [grh_end_level, grh_grid_level_gen, grh_node_level, grh_m_fold_twist, grh_end_index, grh_pi_g_bar, grh_grid_modulus, grh_triangle_modulus, grh_reduce_to_triangle, grh_level_of_subgroup, grh_principal_level]
tags: [lean, lean-source-deps, grh-lean, native]
formal:
  system: lean4
  decl: "Data.endLevel_le_principalLevel"
  module: "New.Exchange.GridMove"
  repo: "https://github.com/lsernau/grh-lean"
  rev: "72fead102f663d5c7a407964a13dc0cf9d977207"
  file: "New/Exchange/GridMove.lean"
  lines: "185-188"
  statement_hash: "753380a486e6"
  proof_hash: "9e281b9fef31"
---

## Statement

Let $`P`$ be a parameter object, $`D`$ an admissible datum for $`P`$, $`\vartheta_1`$ an $`m`$-fold [twist](../definitions/grh_m_fold_twist.md) of $`D`$, $`z`$ a Boolean, and $`b'\in\mathbb N`$, where $`m`$ is the number of theta lifts of $`D`$. Let $`E`$ be the CM field of $`D`$, let $`I=I_z(b',m)`$ be the [index set of the terminal node](../definitions/grh_end_index.md) $`(z,b',m)`$, and let $`\gamma=\overline{\pi_G}^{\,b_1}\in\mathcal O_E`$ be the [grid-level generator](../definitions/grh_grid_level_gen.md), where $`\overline{\pi_G}`$ is the [complex conjugate of the image](../definitions/grh_pi_g_bar.md) of the level element $`\pi_G`$ of $`D`$ in $`\mathcal O_E`$ and $`b_1`$ is the exponent of $`D`$. Then, as subgroups of the finite adelic unitary group $`G_f(E,I)`$,

```math
K^{\mathrm{end}}_{z,b'}\subseteq K(\gamma),
```

where $`K^{\mathrm{end}}_{z,b'}`$ is the [end level](../definitions/grh_end_level.md) of $`\vartheta_1`$ and $`K(\gamma)`$ is the principal level of $`\gamma`$.

Here the end level is the subgroup of the integral stabilizer $`K_0=K_f(E,I)`$ whose reduction modulo the grid modulus of $`\vartheta_1`$ lies in the node level at $`(z,b',m)`$. The principal level consists of those $`g\in K_0`$ for which every entry of $`g-1`$ belongs to $`\gamma\widehat{\mathcal O}_E`$, where $`\widehat{\mathcal O}_E`$ is the ring of integral finite adeles.

## Proof

Put $`p=(z,b',m)`$, let $`\mathfrak m_{\vartheta_1}`$ be the [grid modulus](../definitions/grh_grid_modulus.md) of $`\vartheta_1`$, and let $`\mathfrak m_0=\mathfrak m_{\mathbf 1}`$ be the grid modulus of the trivial $`m`$-fold twist $`\mathbf 1`$. The node index set at $`p`$ is $`I`$. For a modulus $`\mathfrak m`$, write $`\mathrm{red}_{\mathfrak m}`$ for the reduction homomorphism from $`K_0`$ to $`\mathrm{GL}_I(\mathcal O_E/\mathfrak m)`$.

By the definitions of the [triangle modulus](../definitions/grh_triangle_modulus.md) and of the grid modulus, the [triangle modulus](../definitions/grh_triangle_modulus.md) $`\mathfrak m^{\triangle}_{\mathrm{true},\vartheta_1}`$ is $`\mathfrak m_0`$. Both are the modulus obtained from the trivial twist at exponent $`b_1`$. Thus the [reduction to the triangle residue ring](../definitions/grh_reduce_to_triangle.md) at true is the quotient homomorphism $`q`$ from $`\mathcal O_E/\mathfrak m_{\vartheta_1}`$ to $`\mathcal O_E/\mathfrak m_0`$ induced by $`\mathfrak m_{\vartheta_1}\subseteq\mathfrak m_0`$. Let $`q_*`$ be the induced homomorphism on general linear groups, which applies $`q`$ to every matrix entry.

Take $`g\in K^{\mathrm{end}}_{z,b'}`$. By the definition of the [level cut out by a subgroup](../definitions/grh_level_of_subgroup.md), there is a $`k\in K_0`$ whose image in $`G_f(E,I)`$ is $`g`$ and for which $`\mathrm{red}_{\mathfrak m_{\vartheta_1}}(k)\in\bar K_{\vartheta_1,p}`$, the [node level](../definitions/grh_node_level.md) at $`p`$. If $`z`$ is false and $`b'=0`$, the node level is the trivial subgroup, so $`\mathrm{red}_{\mathfrak m_{\vartheta_1}}(k)=1`$ and its image under $`q_*`$ is $`1`$. In every other case the node level is $`\ker q_*`$, which gives the same identity $`q_*(\mathrm{red}_{\mathfrak m_{\vartheta_1}}(k))=1`$.

The compatibility of matrix reduction with quotient maps identifies the underlying matrix of $`q_*(\mathrm{red}_{\mathfrak m_{\vartheta_1}}(k))`$ with that of $`\mathrm{red}_{\mathfrak m_0}(k)`$. Equality of the underlying matrices gives equality in the general linear group. Hence $`\mathrm{red}_{\mathfrak m_0}(k)=1`$. By [the principal ideal of the grid modulus for the trivial twist](grh_grid_modulus_one_ideal.md), the ideal of $`\mathfrak m_0`$ is $`(\gamma)`$. Applying [the criterion for principal level membership by reduction to the identity](grh_mem_principal_level_iff.md) to this ideal equality and the identity reduction of $`k`$ shows that its image $`g`$ lies in $`K(\gamma)`$.


## Formalization

[Pinned Lean declaration](https://github.com/lsernau/grh-lean/blob/72fead102f663d5c7a407964a13dc0cf9d977207/grh-compact/src/New/Exchange/GridMove.lean#L185-L188)

```lean
lemma endLevel_le_principalLevel : endLevel ϑ₁ z b' ≤ principalLevel _ gridLevelGen :=
  fun _ ⟨_, k, a⟩ ↦ a ▸ (Modulus.mem_principalLevel_iff gridModulus_one_ideal _).2
  ((Units.ext (Modulus.factor_reductionK₀ ..)).symm.trans
  (((ite_le_sup ..).trans_eq (bot_sup_eq _) : nodeLevel .. ≤ _) k))
```
