---
type: lemma
title: "Centrality of the Frobenius generator in the Frobenius group"
status: draft
source:
  kind: note
depends_on: []
uses_definitions: [grh_frob_group]
tags: [lean, lean-source-deps, grh-lean, native]
formal:
  system: lean4
  decl: "Lift.FrobGroup.phi_mul_comm"
  module: "Lib.PadicHodge.WachGamma.KisinModuleDefs"
  repo: "https://github.com/lsernau/grh-lean"
  rev: "72fead102f663d5c7a407964a13dc0cf9d977207"
  file: "Lib/PadicHodge/WachGamma/KisinModuleDefs.lean"
  lines: "89-89"
  statement_hash: "95ac89093a95"
  proof_hash: "5a0995da3c54"
---

## Statement

Let $`p`$ be a prime natural number, and let $`\Gamma`$ be a group equipped with a homomorphism to $`G_p=\mathrm{Gal}(\overline{\mathbb Q}_p/\mathbb Q_p)`$ whose image is open. Form the [Frobenius group](../definitions/grh_frob_group.md) $`F=\varphi^{\mathbb Z}\times\Gamma`$, the direct product of $`\mathbb Z`$, written multiplicatively as $`\varphi^{\mathbb Z}`$, with $`\Gamma`$; thus $`\varphi^k\varphi^l=\varphi^{k+l}`$. Let $`\varphi`$ also denote the element $`(\varphi^1,1_\Gamma)`$ of $`F`$. Then for every $`h\in F`$, $`\varphi h=h\varphi`$.

## Proof

Multiplication in the direct product is componentwise, and $`\varphi=(\varphi^1,1_\Gamma)`$ has its first coordinate in the abelian group $`\varphi^{\mathbb Z}`$ and the identity as its second coordinate, so it is central.

## Formalization

[Pinned Lean declaration](https://github.com/lsernau/grh-lean/blob/72fead102f663d5c7a407964a13dc0cf9d977207/grh-compact/src/Lib/PadicHodge/WachGamma/KisinModuleDefs.lean#L89-L89)

```lean
lemma FrobGroup.phi_mul_comm n : Commute φ n := .prod (.all ..) (.one_left _)
```
