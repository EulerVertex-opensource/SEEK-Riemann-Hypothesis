---
type: definition
title: "An $m$-fold twist"
status: draft
depends_on: [grh_data_2, grh_data_twist, grh_lift_index, grh_aut_char, grh_has_weight, grh_g_prod]
tags: [lean, lean-source-deps, grh-lean, native]
formal:
  system: lean4
  decl: "Data.MFoldTwist"
  module: "New.Exchange.LValueRatio"
  repo: "https://github.com/lsernau/grh-lean"
  rev: "72fead102f663d5c7a407964a13dc0cf9d977207"
  file: "New/Exchange/LValueRatio.lean"
  lines: "27-28"
  statement_hash: "696633086a97"
  proof_hash: "0c3fc43fb5c4"
uses_definitions: []
---

## Statement

Fix parameters $`P`$ and admissible data $`D`$ for $`P`$. Write $`E`$ for the CM field of $`D`$ and $`m\in\mathbb N`$ for its number of theta lifts. An $`m`$-fold twist consists of a [twist](grh_data_twist.md) for $`D`$ together with the power condition below. We write $`\mathrm{Twist}^{(m)}`$ for the set of $`m`$-fold twists.

The underlying tame character has three data. These are a character $`\mu\in\widehat{[U(1)]}`$ of $`U(1)(\mathbb A)`$ (a [continuous character trivial on the elements](grh_aut_char.md) of $`E`$), a finite set $`Q`$ of finite places of $`E`$, and a family $`\psi=(\psi_w)_{w\in\Sigma_f}`$ indexed by the set $`\Sigma_f`$ of finite places of $`E`$, where $`\psi_w`$ is a multiplicative character of the residue field $`k_w`$ with values in $`\mathbb C`$. The [weight condition](grh_has_weight.md) with weight $`0`$ and tame part $`\psi`$ requires that $`\{w:\psi_w\ne1\}`$ be finite and that, for every argument $`u`$ of $`\mu`$ whose finite part is integral,

```math
\mu(u)=\left(\prod_{v\in V_E^\infty}u_v^{0}\right)\left(\prod_{w\in\Sigma_f}^{\mathrm f}\psi_w\bigl(\mathrm{red}_w(u_{\mathrm{fin}})\bigr)\right).
```

Here $`0`$ is the zero integer-valued weight, $`u_v`$ is the component at the infinite place $`v`$, and $`\mathrm{red}_w`$ is the reduction modulo $`w`$ of the integral finite part. The finitary product $`\prod^{\mathrm f}`$ multiplies the factors different from $`1`$ when there are finitely many and has value $`1`$ otherwise.

The remaining tame-character conditions require $`\psi_w=1`$ for every finite place $`w\notin Q`$, $`\overline w\notin Q`$ for every $`w\in Q`$, and

```math
\gcd\!\left(gN,\ \prod_{w\in Q}q_w\right)=1,
```

where $`g`$ is the [product of the two level primes](grh_g_prod.md), $`N`$ is the chosen prime level, $`\overline w`$ is the conjugate place and $`q_w`$ is the residue-field cardinality. The underlying twist further requires $`\psi_w\ne1`$ for every $`w\in Q`$.

The additional condition of an $`m`$-fold twist requires that for every $`n\in\mathbb N`$ with $`1\le n\le m`$, and for every $`w\in Q`$,

```math
\psi_w^n\ne1.
```

The powers and the identity in these conditions are taken in the group of multiplicative characters of $`k_w`$.


## Formalization

[Pinned Lean declaration](https://github.com/lsernau/grh-lean/blob/72fead102f663d5c7a407964a13dc0cf9d977207/grh-compact/src/New/Exchange/LValueRatio.lean#L27-L28)

```lean
/-- An m-fold twist: a twist ϑ whose tame part has ψ_wⁿ non-trivial for all w in Q and 1 ≤ n ≤
m. -/
structure Data.MFoldTwist (D :
  Data P) extends D.Twist where pow_ne_one : ∀ n ∈ D.LiftIndex, ∀ w ∈ Q, ψ w ^ n ≠ 1
```
