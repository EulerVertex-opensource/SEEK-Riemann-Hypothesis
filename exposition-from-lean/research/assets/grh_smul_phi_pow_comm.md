---
type: lemma
title: "Kummer chart subgroup elements commute with Frobenius powers in any group action"
status: draft
source:
  kind: note
depends_on: []
uses_definitions: [grh_frob_group, grh_gal_monoid]
tags: [lean, lean-source-deps, grh-lean, native]
formal:
  system: lean4
  decl: "Lift.KummerChart.smul_phi_pow_comm"
  module: "Lib.PadicHodge.WachKisin.KummerChart"
  repo: "https://github.com/lsernau/grh-lean"
  rev: "72fead102f663d5c7a407964a13dc0cf9d977207"
  file: "Lib/PadicHodge/WachKisin/KummerChart.lean"
  lines: "163-164"
  statement_hash: "f0ec2b0547e7"
  proof_hash: "a82e7a43f787"
---

## Statement

Let $`p`$ be a prime natural number, let $`\Gamma`$ be a group equipped with a homomorphism $`j\colon\Gamma\to G_p=\mathrm{Gal}(\overline{\mathbb Q}_p/\mathbb Q_p)`$ with open image, and let $`k`$ be a Kummer chart for $`\Gamma`$ with subgroup $`\Gamma'_k`$. Write $`\varphi^{\mathbb Z}\times\Gamma`$ for the [Frobenius group](../definitions/grh_frob_group.md), with multiplication $`(\varphi^n,h)(\varphi^m,u)=(\varphi^{n+m},hu)`$, and set $`\varphi=(\varphi^1,1_\Gamma)`$. For every $`a\in\mathbb N`$, every $`g`$ in the [Galois submonoid](../definitions/grh_gal_monoid.md) $`\{(\varphi^0,h):h\in\Gamma'_k\}`$, every set $`X`$ with a left action of $`\varphi^{\mathbb Z}\times\Gamma`$, and every $`x\in X`$,

```math
g\cdot(\varphi^a\cdot x)=\varphi^a\cdot(g\cdot x).
```

Here $`g`$ acts through the inclusion of the indicated submonoid in $`\varphi^{\mathbb Z}\times\Gamma`$.

## Proof

Write $`g=(\varphi^0,h)`$ and $`\varphi^a=(u,1_\Gamma)`$, where $`u`$ is the first-factor element indexed by $`a`$. Then $`g\varphi^a=(u,h)=\varphi^a g`$, and the action law gives the claim.

## Formalization

[Pinned Lean declaration](https://github.com/lsernau/grh-lean/blob/72fead102f663d5c7a407964a13dc0cf9d977207/grh-compact/src/Lib/PadicHodge/WachKisin/KummerChart.lean#L163-L164)

```lean
lemma smul_phi_pow_comm {X} [MulAction (FrobGroup Γ) X] (x : X) : g • φ ^ a • x = φ ^ a • g • x :=
  by erw [smul_smul, smul_smul, Commute.pow_right (.prod (.all ..) (.one_right _))]
```
