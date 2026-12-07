---
type: lemma
title: "The chosen infinite-place embeddings restrict to the inclusion of the base field"
status: draft
source:
  kind: note
depends_on: []
uses_definitions: [grh_parameters_k, grh_parameters_e, grh_tower_deg, grh_cm_type_2, grh_gal_of_place, grh_formalization_conventions]
tags: [lean, lean-source-deps, grh-lean, native]
formal:
  system: lean4
  decl: "Parameters.phi_algebraMap"
  module: "New.Data.Different"
  repo: "https://github.com/lsernau/grh-lean"
  rev: "72fead102f663d5c7a407964a13dc0cf9d977207"
  file: "New/Data/Different.lean"
  lines: "148-148"
  statement_hash: "0b548ec1c50a"
  proof_hash: "760ca607cb5d"
---

## Statement

Let $`P`$ consist of natural numbers $`N_0,d`$ such that $`18480\mid N_0`$, $`d`$ is prime, $`N_0\mid 2(d+1)`$, and $`N_0\nmid d+1`$. Let $`s\in\mathbb N`$, set $`K=\mathbb Q(i\sqrt d)\subseteq\mathbb C`$, and let $`E=K(\zeta_{N_1})`$ be the cyclotomic field of order $`N_1=N_0\,3^{\lfloor\log_3s\rfloor+5}2^s`$ over $`K`$ (the product of $`N_0`$ and the [tower degree](../definitions/grh_tower_deg.md) of $`s`$, with the natural-number logarithm at $`s=0`$ read according to item 10 of the [total-function conventions](../definitions/grh_formalization_conventions.md)), with its canonical map $`\iota_E\colon K\to E`$. Let $`L\colon E\hookrightarrow\mathbb C`$ be the fixed $`K`$-algebra embedding used to identify $`\mathrm{Gal}(E/K)`$ with the infinite places of $`E`$. For each such place $`v`$, let $`\sigma_v`$ be the [automorphism attached](../definitions/grh_gal_of_place.md) to $`v`$. The [CM type structure](../definitions/grh_cm_type_2.md) for these parameters chooses $`\Phi_v=L\circ\sigma_v`$ as the embedding representing $`v`$. For every $`v`$ and every $`x\in K`$, this embedding satisfies

```math
\Phi_v(\iota_E(x))=\iota_{\mathbb C}(x),
```

where $`\iota_{\mathbb C}\colon K\hookrightarrow\mathbb C`$ is the inclusion.

## Proof

Fix $`v`$ and $`x`$. The map $`v\mapsto\sigma_v`$ is inverse to the map sending $`\sigma\in\mathrm{Gal}(E/K)`$ to the place induced by $`L\circ\sigma`$. Thus the chosen composite $`L\circ\sigma_v`$ induces $`v`$. Since both maps are $`K`$-algebra homomorphisms, we have $`\sigma_v(\iota_E(x))=\iota_E(x)`$ and $`L(\iota_E(x))=\iota_{\mathbb C}(x)`$. Hence

```math
\Phi_v(\iota_E(x))=L(\sigma_v(\iota_E(x)))=L(\iota_E(x))=\iota_{\mathbb C}(x).
```


## Formalization

[Pinned Lean declaration](https://github.com/lsernau/grh-lean/blob/72fead102f663d5c7a407964a13dc0cf9d977207/grh-compact/src/New/Data/Different.lean#L148-L148)

```lean
@[simp] lemma phi_algebraMap v x : Φ v (algebraMap P.K (P.E s) x) = x := by simp [Φ]
```
