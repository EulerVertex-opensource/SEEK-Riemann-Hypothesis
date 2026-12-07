---
type: definition
title: "Left-translation permutation of the infinite places"
status: draft
depends_on: [grh_parameters_phi, grh_parameters_2, grh_tower_deg, grh_gal_of_place]
tags: [lean, lean-source-deps, grh-lean, native]
formal:
  system: lean4
  decl: "Parameters.placePerm"
  module: "New.Data.Different"
  repo: "https://github.com/lsernau/grh-lean"
  rev: "72fead102f663d5c7a407964a13dc0cf9d977207"
  file: "New/Data/Different.lean"
  lines: "224-224"
  statement_hash: "b16f93c4738f"
  proof_hash: "030e455ac7a5"
uses_definitions: []
---

## Statement

Let $`P=(N_0,d)`$ be a [parameter record](grh_parameters_2.md) with $`N_0,d\in\mathbb N`$, $`18480\mid N_0`$, $`d`$ prime, $`N_0\mid 2(d+1)`$, and $`N_0\nmid d+1`$. For $`s\in\mathbb N`$, put $`K=\mathbb Q(i\sqrt d)\subseteq\mathbb C`$, let $`N_1=N_0\cdot 3^{\lfloor\log_3 s\rfloor+5}2^s`$ (with the [tower degree](grh_tower_deg.md) of $`s`$ as second factor), and let $`E`$ be the $`N_1`$-th cyclotomic field over $`K`$. Write $`\Phi`$ for the [set of infinite places](grh_parameters_phi.md) of $`E`$ and $`v_j`$ for the infinite place induced by an embedding $`j\colon E\hookrightarrow\mathbb C`$.

Write $`\iota\colon E\hookrightarrow\mathbb C`$ for the fixed $`K`$-embedding used in the construction. The group law on $`\Phi`$ is transported from $`\mathrm{Gal}(E/K)`$ along the bijection $`g\mapsto v_{\iota\circ g}`$. For $`v\in\Phi`$, the chosen embedding is $`\phi_v=\iota\circ\sigma_v`$, where $`v\mapsto\sigma_v`$ is the inverse group [isomorphism from infinite places to the Galois group](grh_gal_of_place.md). Thus $`\phi_1=\iota`$, with $`1`$ the identity of $`\Phi`$.

For each $`\sigma\in\mathrm{Gal}(\mathbb C/K)`$, the group of field automorphisms of $`\mathbb C`$ fixing $`K`$ pointwise, we write $`v\mapsto\sigma\cdot v`$ for the permutation of $`\Phi`$ given by

```math
\sigma\cdot v=a_\sigma v,\qquad a_\sigma=v_{\sigma\circ\phi_1}.
```

Its inverse sends $`v`$ to $`a_\sigma^{-1}v`$.


## Formalization

[Pinned Lean declaration](https://github.com/lsernau/grh-lean/blob/72fead102f663d5c7a407964a13dc0cf9d977207/grh-compact/src/New/Data/Different.lean#L224-L224)

```lean
/-- For an automorphism σ of ℂ fixing K pointwise, the permutation of the infinite places of E given
by multiplication by the place of the embedding σ∘Φ₁. -/
def Parameters.placePerm {P} s (σ : Gal(ℂ/K P)) := Equiv.mulLeft (.mk (.comp σ (Φ 1)) : P.Φ s)
```
