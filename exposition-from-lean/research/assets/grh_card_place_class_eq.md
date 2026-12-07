---
type: lemma
title: "Number of infinite places with trivial class modulo the base modulus"
status: draft
source:
  kind: note
depends_on: [grh_card_infinite_place_e]
uses_definitions: [grh_parameters_place_class, grh_tower_deg, grh_parameters_2, grh_place_mul_equiv]
tags: [lean, lean-source-deps, grh-lean, grh-batch1]
formal:
  system: lean4
  decl: "Parameters.card_placeClass_eq"
  module: "New.Data.Different"
  repo: "https://github.com/lsernau/grh-lean"
  rev: "72fead102f663d5c7a407964a13dc0cf9d977207"
  file: "New/Data/Different.lean"
  lines: "174-176"
  statement_hash: "73d833c0117e"
  proof_hash: "8717194c2a8e"
---

## Statement

For every [parameter record](../definitions/grh_parameters_2.md) $`P=(N_0,d)`$ and every $`s\in\mathbb N`$, given the divisibility $`N_0\mid N_1(P,s)`$, let
```math
T(s)=3^{\lfloor\log_3 s\rfloor+5}2^s,
\qquad N_1(P,s)=N_0T(s).
```
Here $`T(s)`$ is the [tower degree](../definitions/grh_tower_deg.md), and $`\lfloor\log_3 s\rfloor`$ is read as $`0`$ for $`s=0`$. Let $`\Phi=\Phi(P,s)`$ be the group of infinite places of $`E(P,s)`$, with the group structure specified by $`P`$, and let
```math
\mathrm{cyc}_{N_0}:\Phi\longrightarrow(\mathbb Z/N_0\mathbb Z)^\times
```
be the [reduction of the cyclotomic class](../definitions/grh_parameters_place_class.md): the [cyclotomic isomorphism](../definitions/grh_place_mul_equiv.md) $`\mathrm{cyc}`$ to $`(\mathbb Z/N_1(P,s)\mathbb Z)^\times`$, followed by reduction modulo $`N_0`$. Then
```math
\#\{v\in\Phi:\mathrm{cyc}_{N_0}(v)=1\}=T(s).
```

## Proof

Write $`G=\Phi`$, $`n=N_0`$, $`m=N_1(P,s)`$, and $`T=T(s)`$. [The count of infinite places in the cyclotomic tower](grh_card_infinite_place_e.md) gives
```math
|G|=T\varphi(n),
```
where $`\varphi`$ is Euler’s totient function. Since $`G`$ is a group, it contains its identity, so $`|G|>0`$. Consequently $`\varphi(n)>0`$. In particular $`n\ne0`$, because the natural-number totient has $`\varphi(0)=0`$. Also $`T>0`$ by its displayed formula, and hence $`m=nT>0`$.

The map $`\mathrm{cyc}`$ is a group isomorphism from $`G`$ to $`(\mathbb Z/m\mathbb Z)^\times`$. Since $`n\mid m`$ and $`m\ne0`$, reduction from $`(\mathbb Z/m\mathbb Z)^\times`$ to $`(\mathbb Z/n\mathbb Z)^\times`$ is surjective. Thus their composite $`\mathrm{cyc}_{N_0}`$ is surjective. Its image therefore has cardinality $`\varphi(n)`$: for a positive modulus $`n`$, the units are precisely the residue classes relatively prime to $`n`$, which Euler’s totient counts. This includes $`n=1`$, whose unit group has one element.

Put $`H=\ker\mathrm{cyc}_{N_0}`$. By the first isomorphism theorem, the index of $`H`$ in $`G`$ equals the cardinality of the image of $`\mathrm{cyc}_{N_0}`$, so $`[G:H]=\varphi(n)`$. Lagrange's theorem now gives
```math
|H|\varphi(n)=|G|=T\varphi(n).
```
Since $`\varphi(n)>0`$, cancellation in the natural numbers yields $`|H|=T`$. Finally, membership in $`H`$ is the equation $`\mathrm{cyc}_{N_0}(v)=1`$, so this kernel cardinality is the finite-set cardinality in the statement. This proves the assertion.

## Formalization

[Pinned Lean declaration](https://github.com/lsernau/grh-lean/blob/72fead102f663d5c7a407964a13dc0cf9d977207/grh-compact/src/New/Data/Different.lean#L174-L176)

```lean
lemma Parameters.card_placeClass_eq d : #{v | @placeClass P s P.N₀ d v = 1} = towerDeg
  s := by simpa [card_infinitePlace_E, ne, placeClass, Subgroup.index_ker, Fintype.card_subtype,
  unitsMap_surjective, ↓MonoidHom.mem_ker] using! (P.placeClass d).ker.card_mul_index
```
