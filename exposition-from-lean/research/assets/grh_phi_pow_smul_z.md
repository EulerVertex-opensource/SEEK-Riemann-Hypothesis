---
type: lemma
title: "Iterated Frobenius on the Kummer chart coordinate"
status: draft
source:
  kind: note
depends_on: []
uses_definitions: [grh_kummer_chart, grh_frob_group]
tags: [lean, lean-source-deps, grh-lean, native]
formal:
  system: lean4
  decl: "Lift.KummerChart.phi_pow_smul_z"
  module: "Lib.PadicHodge.WachKisin.KummerChart"
  repo: "https://github.com/lsernau/grh-lean"
  rev: "72fead102f663d5c7a407964a13dc0cf9d977207"
  file: "Lib/PadicHodge/WachKisin/KummerChart.lean"
  lines: "166-166"
  statement_hash: "16d2bf8a176b"
  proof_hash: "16dfd6a45b8c"
---

## Statement

Let $`p`$ be a prime natural number, let $`\Gamma`$ be a group equipped with a homomorphism $`j\colon\Gamma\to G_p=\mathrm{Gal}(\overline{\mathbb Q}_p/\mathbb Q_p)`$ with open image, and let $`k`$ be a [Kummer chart](../definitions/grh_kummer_chart.md) for this data. Write $`z\in A_{\inf}=W(\mathcal O^\flat)`$ for the image of the formal variable $`X`$ under the underlying chart map, where $`\mathcal O^\flat`$ is the tilt of the ring of integers of $`\mathbb C_p`$. Let $`\varphi=(\varphi^1,1_\Gamma)`$ be the Frobenius element of the [Frobenius group](../definitions/grh_frob_group.md) $`\varphi^{\mathbb Z}\times\Gamma`$, acting on $`A_{\inf}`$. For every $`a\in\mathbb N`$, the following equality holds in $`A_{\inf}`$:

```math
\varphi^a\cdot z=z^{p^a}.
```

## Proof

By the chart axiom $`z`$ is a Teichmüller lift $`[\varpi^\flat]`$, and the action of $`\varphi^a`$ on $`A_{\inf}`$ is the Witt-vector map induced by $`x\mapsto x^{p^a}`$, which sends the lift to $`[(\varpi^\flat)^{p^a}]=z^{p^a}`$.

## Formalization

[Pinned Lean declaration](https://github.com/lsernau/grh-lean/blob/72fead102f663d5c7a407964a13dc0cf9d977207/grh-compact/src/Lib/PadicHodge/WachKisin/KummerChart.lean#L166-L166)

```lean
lemma phi_pow_smul_z : φ ^ a • k.z.1 = k.z ^ p ^ a := by simp [phi_pow_smul, k.z_eq_teichmuller]
```
