---
type: definition
title: "Cyclotomic isomorphism from infinite places to residue-class units"
status: draft
depends_on: [grh_gal_of_place, grh_parameters_2]
tags: [lean, lean-source-deps, grh-lean, native]
formal:
  system: lean4
  decl: "Parameters.placeMulEquiv"
  module: "New.Data.Different"
  repo: "https://github.com/lsernau/grh-lean"
  rev: "72fead102f663d5c7a407964a13dc0cf9d977207"
  file: "New/Data/Different.lean"
  lines: "131-131"
  statement_hash: "0a48541acd4f"
  proof_hash: "4268bd82d988"
uses_definitions: []
---

## Statement

Let $`P`$ be a [parameter record](grh_parameters_2.md), consisting of natural numbers $`N_0,d`$ such that $`18480\mid N_0`$, $`d`$ is prime, $`N_0\mid 2(d+1)`$, and $`N_0\nmid d+1`$. For each $`s\in\mathbb N`$, set $`N_1=N_0\,3^{\lfloor\log_3 s\rfloor+5}2^s`$, where $`\lfloor\log_3 s\rfloor`$ is the floor of the base-$`3`$ logarithm for $`s\ge 1`$ and is read as $`0`$ for $`s=0`$. Let $`K=\mathbb Q(i\sqrt d)\subseteq\mathbb C`$, let $`E`$ be the cyclotomic extension of $`K`$ obtained by adjoining a primitive $`N_1`$-th root of unity, and let $`\Phi`$ be the set of infinite places of $`E`$.

Equip $`\Phi`$ with the group law transported from $`\mathrm{Gal}(E/K)`$ along the bijection $`b(\sigma)=v_{\ell\circ\sigma}`$, where $`\ell:E\to\mathbb C`$ is the fixed $`K`$-embedding used in the construction and $`v_j`$ denotes the infinite place of an embedding $`j\colon E\to\mathbb C`$. Its inverse $`b^{-1}`$ is the [isomorphism from infinite places to the Galois group](grh_gal_of_place.md) $`v\mapsto\sigma_v`$. Write $`C:\mathrm{Gal}(E/K)\xrightarrow{\sim}(\mathbb Z/N_1\mathbb Z)^\times`$ for the cyclotomic character $`\sigma_a\mapsto a`$, where $`\sigma_a(\zeta)=\zeta^a`$; it uses the irreducibility of the $`N_1`$-th cyclotomic polynomial over $`K`$.

We write $`\mathrm{cyc}\colon\Phi\xrightarrow{\sim}(\mathbb Z/N_1\mathbb Z)^\times`$ for the multiplicative bijection with forward and inverse maps
```math
\mathrm{cyc}(v)=C(\sigma_v),\qquad \mathrm{cyc}^{-1}(a)=b(C^{-1}(a))=v_{\ell\circ C^{-1}(a)}.
```
It satisfies $`\mathrm{cyc}^{-1}(\mathrm{cyc}(v))=v`$ for every $`v\in\Phi`$, $`\mathrm{cyc}(\mathrm{cyc}^{-1}(a))=a`$ for every $`a\in(\mathbb Z/N_1\mathbb Z)^\times`$, and $`\mathrm{cyc}(vw)=\mathrm{cyc}(v)\mathrm{cyc}(w)`$ for every $`v,w\in\Phi`$.


## Formalization

[Pinned Lean declaration](https://github.com/lsernau/grh-lean/blob/72fead102f663d5c7a407964a13dc0cf9d977207/grh-compact/src/New/Data/Different.lean#L131-L131)

```lean
/-- The group isomorphism from the group Φ of infinite places of E to (ℤ/N₁)^×: the
identification Φ = Gal(E/K) (`Parameters.galOfPlace`) followed by the cyclotomic character. -/
def placeMulEquiv := (P.galOfPlace s).trans (autEquivPow _ (P.irreducible_cyclotomic s))
```
