---
type: definition
title: "Gram factor of an auxiliary pair"
status: draft
depends_on: [grh_std_level_index, grh_aux_pair_level_group, grh_rank_diff, grh_aux_pair_2]
tags: [lean, lean-source-deps, grh-lean, native]
formal:
  system: lean4
  decl: "AuxPair.gramFactor"
  module: "New.Exchange.CharacterLiftNorm"
  repo: "https://github.com/lsernau/grh-lean"
  rev: "72fead102f663d5c7a407964a13dc0cf9d977207"
  file: "New/Exchange/CharacterLiftNorm.lean"
  lines: "79-80"
  statement_hash: "c060e1bf2c83"
  proof_hash: "465da426c0cc"
uses_definitions: []
---

## Statement

Let $`E`$ be a CM number field equipped with a CM type, let $`r`$ and $`n`$ be finite index sets, and let $`O`$ be an [auxiliary pair](grh_aux_pair_2.md) over $`E`$ with source index set $`r`$ and target index set $`n`$. Write $`a=|r|`$, $`b=|n|`$, and $`t=b-a`$, the [rank difference](grh_rank_diff.md) $`\Delta_O`$. The auxiliary pair includes the inequality $`a< b`$, so the natural-number subtraction defining $`t`$ is ordinary subtraction.

Let $`I_M`$ and $`I_Q`$ be the chosen-place and twist-place index sets of $`O`$, with corresponding finite places $`v_i`$ and $`w_j`$. Write $`M=\prod_{i\in I_M}\mathfrak p_{v_i}`$ and $`Q=\prod_{j\in I_Q}\mathfrak p_{w_j}`$ for the products of their prime ideals in $`\mathcal O_E`$. Set $`R=\mathcal O_E/(MQ)`$, the residue ring of the level modulus with exponent $`1`$ and with the twist factor included. For a finite place $`w`$, let $`k_w`$ be its residue field and let $`\mathrm Nw=|k_w|`$ be its absolute norm. Put $`\gamma=\left|\prod_{j\in I_Q}\mathrm{GL}_a(k_{w_j})\right|`$.

Let $`K_0`$ be the stabilizer of the standard integral lattice in the finite adelic unitary group of the identity Hermitian form on $`n`$ coordinates. Let $`K_O`$ be the [congruence subgroup attached](grh_aux_pair_level_group.md) to $`O`$, the subgroup of $`K_0`$ whose reductions at each $`v_i`$ fix the basis vectors indexed by the image of the injection $`u_O\colon r\hookrightarrow n`$, and whose reductions at each $`w_j`$ preserve the span of the remaining basis vectors.

We write $`\delta_O`$ for the Gram factor of $`O`$, the complex number

```math
\delta_O=
\frac{[K_0:K_O\cap K_0]\,\gamma^2\left(\prod_{j\in I_Q}\mathrm Nw_j\right)^{ta}}
{|\mathrm{GL}_a(R)|}.
```

The [standard level index](grh_std_level_index.md) $`[K_0:K_O\cap K_0]`$ is taken to be $`0`$ when it is infinite. All counts and the norm product are viewed in $`\mathbb C`$ in the formula. Empty products have value $`1`$, and the empty product of groups is the trivial group.


## Formalization

[Pinned Lean declaration](https://github.com/lsernau/grh-lean/blob/72fead102f663d5c7a407964a13dc0cf9d977207/grh-compact/src/New/Exchange/CharacterLiftNorm.lean#L79-L80)

```lean
/-- The number [K₀ : K′ ∩ K₀] γ² (∏_{w∈Q} Nw)^{tr} / #GL_r(R), with K′ = `AuxPair.levelGroup`, γ =
∏_{w∈Q} #GL_r(𝔽_w), R = O_E/MQ. -/
noncomputable def AuxPair.gramFactor : ℂ := stdLevelIndex O.levelGroup * Nat.card (O.TwistGL r) ^ 2
  * (∏ w, (O.twistPlace w).q) ^ (O.rankDiff * card r) / card (GL r (O.levelModulus 1).ResRing)
```
