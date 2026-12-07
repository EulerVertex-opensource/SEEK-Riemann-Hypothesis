---
type: definition
title: "Triangle modulus"
status: draft
depends_on: [grh_m_fold_twist, grh_data_u1d52a, grh_data_b1, grh_data_2, grh_round_up]
tags: [lean, lean-source-deps, grh-lean, native]
formal:
  system: lean4
  decl: "Data.triangleModulus"
  module: "New.Exchange.GridModuli"
  repo: "https://github.com/lsernau/grh-lean"
  rev: "72fead102f663d5c7a407964a13dc0cf9d977207"
  file: "New/Exchange/GridModuli.lean"
  lines: "133-133"
  statement_hash: "e4a9f5704423"
  proof_hash: "13cc8cc8e826"
uses_definitions: []
---

## Statement

Let $`P`$ be a parameter record, let $`D`$ be [admissible data](grh_data_2.md) for $`P`$, and write $`E`$ for the associated CM field at the exponent $`s`$ of $`D`$. For a Boolean $`z`$ and an $`m`$-fold [twist](grh_m_fold_twist.md) $`\vartheta`$ of $`D`$, let $`M`$ be the product of the prime ideals indexed by the chosen family of places above $`g_0`$ and $`g_1`$. Let $`Q_\vartheta`$ be the product of the prime ideals in the finite set of places carried by the underlying tame character of $`\vartheta`$. The empty product is the unit ideal. Write $`b_1=N_1\lceil (a/x)/N_1\rceil`$ for the [exponent](grh_data_b1.md) $`b_1`$ of $`D`$, the [rounding up](grh_round_up.md) of the quotient of the scales $`a`$ and $`x`$ of $`D`$.

We write $`\mathfrak m^{\triangle}_{z,\vartheta}`$ for the triangle modulus, the modulus over $`E`$ with ideal in $`\mathcal O_E`$ given by

```math
\mathfrak m^{\triangle}_{z,\vartheta}=
\begin{cases}
M Q_\vartheta, & z=\mathrm{false},\\
M^{b_1}, & z=\mathrm{true}.
\end{cases}
```

Both branches include the tame-character factor of the [level modulus attached to the data](grh_data_u1d52a.md). The true branch selects the trivial twist, whose set of tame places is empty, so its factor is the unit ideal. Ideal powers use the convention $`M^0=\mathcal O_E`$.

It is required that $`\mathfrak m^{\triangle}_{z,\vartheta}\ne (0)`$ and that for every finite place $`\mathfrak p`$ of $`E`$, viewed as a nonzero prime ideal of $`\mathcal O_E`$, containment $`\mathfrak m^{\triangle}_{z,\vartheta}\subseteq\mathfrak p`$ implies $`\mathfrak m^{\triangle}_{z,\vartheta}\not\subseteq\overline{\mathfrak p}`$, where $`\overline{\mathfrak p}`$ is the complex-conjugate prime ideal.


## Formalization

[Pinned Lean declaration](https://github.com/lsernau/grh-lean/blob/72fead102f663d5c7a407964a13dc0cf9d977207/grh-compact/src/New/Exchange/GridModuli.lean#L133-L133)

```lean
/-- The modulus of the triangle z: MQ for the twist ϑ if z is false, M^{b₁}Q for the trivial
twist if true; M, Q are the products of the chosen places over g and of the twist. -/
noncomputable abbrev triangleModulus z (ϑ : D.MFoldTwist) := D.𝔪 (cond z 1 ϑ :) (cond z D.b₁ 1)
```
