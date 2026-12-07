---
type: definition
title: "Infinite place associated to an integer"
status: draft
depends_on: [grh_place_mul_equiv, grh_parameters_2, grh_gal_of_place]
tags: [lean, lean-source-deps, grh-lean, grh-batch1]
formal:
  system: lean4
  decl: "Parameters.placeOfInt"
  module: "New.Data.Different"
  repo: "https://github.com/lsernau/grh-lean"
  rev: "72fead102f663d5c7a407964a13dc0cf9d977207"
  file: "New/Data/Different.lean"
  lines: "135-135"
  statement_hash: "5a04a20aa70d"
  proof_hash: "b7e390255e70"
uses_definitions: []
---

## Statement

For each [parameter record](grh_parameters_2.md) $`P=(N_0,d)`$ with $`N_0,d\in\mathbb N`$, $`18480\mid N_0`$, $`d`$ prime, $`N_0\mid 2(d+1)`$ and $`N_0\nmid d+1`$, and each $`s\in\mathbb N`$, this definition assigns to an integer the infinite place corresponding to its residue class when that class is a unit, and the identity place otherwise.

Put $`N=N_1(P,s)`$, $`K=\mathbb Q(i\sqrt d)`$, $`E=K(\zeta_N)`$, and let $`\Phi=V_E^\infty`$ be the set of infinite places of $`E`$, equipped with the commutative group structure transported from $`\mathrm{Gal}(E/K)`$. Write
```math
\mathrm{cyc}=\alpha\circ(v\mapsto\sigma_v):\Phi\xrightarrow{\sim}(\mathbb Z/N\mathbb Z)^\times
```
for the [cyclotomic isomorphism from infinite places to residue-class units](grh_place_mul_equiv.md), where $`v\mapsto\sigma_v`$ is the [isomorphism from infinite places to the Galois group](grh_gal_of_place.md) and $`\alpha`$ is the cyclotomic isomorphism $`\sigma_a\mapsto a`$ (with $`\sigma_a(\zeta)=\zeta^a`$), which uses the irreducibility of the $`N`$-th cyclotomic polynomial over $`K`$. For $`\nu\in\mathbb Z`$, we write $`\mathrm{cyc}^{-1}(\nu)\in\Phi`$ for the infinite place
```math
\mathrm{cyc}^{-1}(\nu)=
\begin{cases}
\mathrm{cyc}^{-1}(u_\nu),&\text{if }\bar\nu\text{ is a unit in }\mathbb Z/N\mathbb Z,\\
1_\Phi,&\text{otherwise},
\end{cases}
```
where $`\bar\nu`$ is the residue class of $`\nu`$ in $`\mathbb Z/N\mathbb Z`$, and $`u_\nu`$ is the unique element of its unit group with underlying element $`\bar\nu`$. Here $`\mathbb Z/N\mathbb Z`$ is read as $`\mathbb Z`$ when $`N=0`$, and $`1_\Phi`$ denotes the identity for the transported group structure.


## Formalization

[Pinned Lean declaration](https://github.com/lsernau/grh-lean/blob/72fead102f663d5c7a407964a13dc0cf9d977207/grh-compact/src/New/Data/Different.lean#L135-L135)

```lean
def placeOfInt ν := if h : IsUnit (Int.cast ν) then (P.placeMulEquiv s).symm h.unit else 1
```
