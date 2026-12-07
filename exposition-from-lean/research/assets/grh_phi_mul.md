---
type: lemma
title: "Compatibility of infinite-place embeddings with Galois composition"
status: draft
source:
  kind: note
depends_on: []
uses_definitions: [grh_gal_of_place, grh_parameters_k, grh_parameters_e, grh_parameters_n1, grh_cm_type_2]
tags: [lean, lean-source-deps, grh-lean, native]
formal:
  system: lean4
  decl: "Parameters.phi_mul"
  module: "New.Data.Different"
  repo: "https://github.com/lsernau/grh-lean"
  rev: "72fead102f663d5c7a407964a13dc0cf9d977207"
  file: "New/Data/Different.lean"
  lines: "183-183"
  statement_hash: "07a3f82cc307"
  proof_hash: "98b13e74510c"
---

## Statement

Let $`P=(N_0,d)`$ be a parameter record with $`N_0,d\in\mathbb N`$, $`18480\mid N_0`$, $`d`$ prime, $`N_0\mid 2(d+1)`$, and $`N_0\nmid d+1`$. Let $`s\in\mathbb N`$, set $`K=K(P)=\mathbb Q(i\sqrt d)\subseteq\mathbb C`$, the [imaginary quadratic field](../definitions/grh_parameters_k.md) of $`P`$, and let $`E=E(P,s)`$ [↗](../definitions/grh_parameters_e.md) be the cyclotomic field of order $`N_1(P,s)`$ [↗](../definitions/grh_parameters_n1.md) over $`K`$. Equip the infinite places of $`E`$ with the group law transported from $`\mathrm{Gal}(E/K)`$ by the [isomorphism](../definitions/grh_gal_of_place.md) $`w\mapsto\sigma_w`$, so that $`\sigma_w`$ is the automorphism corresponding to a place $`w`$. Let $`\iota\colon E\hookrightarrow\mathbb C`$ be the fixed $`K`$-algebra embedding used in this transport. Use the [CM type structure](../definitions/grh_cm_type_2.md) on $`E`$ that chooses $`\Phi(w)=\iota\circ\sigma_w`$ at every infinite place $`w`$. Then for every infinite place $`v`$ of $`E`$, every infinite place $`v'`$ of $`E`$, and every $`x\in E`$,
```math
\Phi(vv')(x)=\Phi(v)\bigl(\sigma_{v'}(x)\bigr).
```

## Proof

The bijection sending $`\sigma\in\mathrm{Gal}(E/K)`$ to the place induced by $`\iota\circ\sigma`$ is inverse to $`w\mapsto\sigma_w`$. Thus $`\iota\circ\sigma_w`$ induces $`w`$, as required for the chosen representative. The map $`w\mapsto\sigma_w`$ is a multiplicative isomorphism, so $`\sigma_{vv'}=\sigma_v\sigma_{v'}`$. Multiplication of Galois automorphisms is composition, with the right-hand factor applied first. Hence
```math
\Phi(vv')(x)
=\iota\bigl(\sigma_{vv'}(x)\bigr)
=\iota\bigl(\sigma_v(\sigma_{v'}(x))\bigr)
=\Phi(v)\bigl(\sigma_{v'}(x)\bigr).
```


## Formalization

[Pinned Lean declaration](https://github.com/lsernau/grh-lean/blob/72fead102f663d5c7a407964a13dc0cf9d977207/grh-compact/src/New/Data/Different.lean#L183-L183)

```lean
lemma Parameters.phi_mul v v' x : Φ (v * v') x = Φ v (P.galOfPlace s v' x) := by simp [Φ]
```
