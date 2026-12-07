---
type: definition
title: "Isomorphism from infinite places to the Galois group"
status: draft
depends_on: [grh_parameters_phi, grh_parameters_e, grh_parameters_k, grh_parameters_2, grh_tower_deg]
tags: [lean, lean-source-deps, grh-lean, native]
formal:
  system: lean4
  decl: "Parameters.galOfPlace"
  module: "New.Data.Different"
  repo: "https://github.com/lsernau/grh-lean"
  rev: "72fead102f663d5c7a407964a13dc0cf9d977207"
  file: "New/Data/Different.lean"
  lines: "127-127"
  statement_hash: "7ec1aeb0f84b"
  proof_hash: "f631c5e5e686"
uses_definitions: []
---

## Statement

Let $`P=(N_0,d)`$ be a [parameter record](grh_parameters_2.md) with $`N_0,d\in\mathbb N`$, $`18480\mid N_0`$, $`d`$ prime, $`N_0\mid 2(d+1)`$, and $`N_0\nmid(d+1)`$. For each $`s\in\mathbb N`$, put $`K=\mathbb Q(i\sqrt d)\subseteq\mathbb C`$ (the [imaginary quadratic field](grh_parameters_k.md) of $`P`$), $`N_1=N_0\cdot 3^{\lfloor\log_3 s\rfloor+5}2^s`$ (with the [tower degree](grh_tower_deg.md) of $`s`$ as second factor), and let $`E=K(\zeta_{N_1})`$ be the [cyclotomic extension](grh_parameters_e.md) of $`K`$. Let $`\Phi`$ be the [set of infinite places](grh_parameters_phi.md) of $`E`$, and let $`\lambda:E\hookrightarrow\mathbb C`$ be the fixed $`K`$-algebra embedding used to define the commutative group structure on $`\Phi`$. For an embedding $`j\colon E\hookrightarrow\mathbb C`$, write $`v_j`$ for the infinite place it induces. The group law on $`\Phi`$ is transported from $`\mathrm{Gal}(E/K)`$ along the bijection

```math
\sigma\longmapsto v_{\lambda\circ\sigma}.
```

Here $`v_{\lambda\circ\sigma}`$ is the place represented by the absolute value $`x\mapsto |\lambda(\sigma(x))|`$. We write $`v\mapsto\sigma_v`$ for the multiplicative isomorphism $`\Phi\to\mathrm{Gal}(E/K)`$ inverse to this bijection. It sends $`v`$ to the unique $`K`$-automorphism $`\sigma_v`$ for which $`v=v_{\lambda\circ\sigma_v}`$. In the cyclotomic labeling, the place named by $`a`$ maps to the automorphism determined by $`\sigma_v(\zeta)=\zeta^a`$ for a primitive $`N_1`$-th root of unity $`\zeta`$ in $`E`$.


## Formalization

[Pinned Lean declaration](https://github.com/lsernau/grh-lean/blob/72fead102f663d5c7a407964a13dc0cf9d977207/grh-compact/src/New/Data/Different.lean#L127-L127)

```lean
/-- The isomorphism v ↦ σ_v from the group of infinite places of E to Gal(E/K): the place named
by a goes to the automorphism ζ ↦ ζ^a. -/
def galOfPlace : P.Φ s ≃* Gal(P.E s/P.K) := Equiv.mulEquiv _
```
