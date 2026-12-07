---
type: lemma
title: "Reduction of the place associated with a coprime integer"
status: draft
source:
  kind: note
depends_on: []
uses_definitions: [grh_parameters_place_class, grh_place_of_int, grh_parameters_2, grh_tower_deg, grh_parameters_e, grh_parameters_phi, grh_place_mul_equiv]
tags: [lean, lean-source-deps, grh-lean, grh-batch1]
formal:
  system: lean4
  decl: "Parameters.placeClass_placeOfInt"
  module: "New.Data.Different"
  repo: "https://github.com/lsernau/grh-lean"
  rev: "72fead102f663d5c7a407964a13dc0cf9d977207"
  file: "New/Data/Different.lean"
  lines: "199-202"
  statement_hash: "c87236da41aa"
  proof_hash: "99e17a451003"
---

## Statement

Let $`P`$ be a [parameter record](../definitions/grh_parameters_2.md) consisting of natural numbers $`N_0`$ and $`d`$ satisfying
```math
18480\mid N_0,\qquad d\text{ is prime},\qquad N_0\mid 2(d+1),\qquad N_0\nmid d+1.
```
For $`s\in\mathbb N`$, put
```math
T_s=3^{\lfloor\log_3s\rfloor+5}2^s,\qquad N_1(s)=N_0T_s,
```
where $`\lfloor\log_3s\rfloor`$ is read as $`0`$ for $`s=0`$; thus $`T_s`$ is the [tower degree](../definitions/grh_tower_deg.md) of $`s`$. Let $`E=E(P,s)`$ be the [cyclotomic extension](../definitions/grh_parameters_e.md) of $`K=\mathbb Q(i\sqrt d)`$, and let $`\Phi=V_E^\infty`$ be its [set of infinite places](../definitions/grh_parameters_phi.md), with the group structure transported from $`\mathrm{Gal}(E/K)`$. Write
```math
\mathrm{cyc}:\Phi\longrightarrow (\mathbb Z/N_1(s)\mathbb Z)^\times
```
for the [cyclotomic group isomorphism](../definitions/grh_place_mul_equiv.md). The [infinite place attached to an integer](../definitions/grh_place_of_int.md) $`\nu`$, written $`\mathrm{cyc}^{-1}(\nu)`$, is the inverse isomorphism applied to the unit represented by $`\nu`$ if that residue is a unit, and is the identity otherwise. For $`m\mid N_1(s)`$, the [map](../definitions/grh_parameters_place_class.md) $`\mathrm{cyc}_m`$ is $`\mathrm{cyc}`$ followed by reduction of units modulo $`m`$.

For every $`s\in\mathbb N`$ and $`\nu\in\mathbb Z`$, if $`\nu`$ and $`N_0`$ are coprime in $`\mathbb Z`$, that is, there exist $`a,b\in\mathbb Z`$ with $`a\nu+bN_0=1`$, then for every $`m\in\mathbb N`$ with $`m\mid N_1(s)`$,
```math
\mathrm{cyc}_m\bigl(\mathrm{cyc}^{-1}(\nu)\bigr)
=\nu\quad\text{in }\mathbb Z/m\mathbb Z.
```
Here the left side is the underlying residue class of the unit, and the right side is the residue class of the integer $`\nu`$. The convention is $`\mathbb Z/0\mathbb Z=\mathbb Z`$.

## Proof

Fix $`P,s,\nu`$ and the stated coprimality hypothesis. Since both $`2`$ and $`3`$ divide $`18480`$, they divide $`N_0`$. Coprimality with $`N_0`$ therefore implies coprimality with each of $`2`$ and $`3`$: explicitly, substituting $`N_0=2k`$ or $`N_0=3\ell`$ into a Bézout identity for $`\nu`$ and $`N_0`$ gives the required Bézout identities. By symmetry, $`N_0`$, $`2`$, and $`3`$ are each coprime to $`\nu`$.

Since coprimality to $`\nu`$ passes to powers of $`3`$ and $`2`$, and then to their products, we obtain
```math
N_0\,3^{\lfloor\log_3s\rfloor+5}2^s\ \text{and}\ \nu\ \text{are coprime}.
```
Thus $`N_1(s)`$ and $`\nu`$ are coprime. Hence the residue class of $`\nu`$ in $`\mathbb Z/N_1(s)\mathbb Z`$ is a unit. Let $`u`$ denote this unit, whose underlying element is the residue class of $`\nu`$. The unit case of the definition of $`\mathrm{cyc}^{-1}(\nu)`$ therefore applies, yielding
```math
\mathrm{cyc}^{-1}(\nu)=\mathrm{cyc}^{-1}(u),
```
where on the right $`\mathrm{cyc}^{-1}`$ is the inverse of the isomorphism $`\mathrm{cyc}`$. Now fix $`m\in\mathbb N`$ with $`m\mid N_1(s)`$, and let $`r:\mathbb Z/N_1(s)\mathbb Z\to\mathbb Z/m\mathbb Z`$ be the reduction homomorphism and $`r^\times`$ the induced map on unit groups. The definition of $`\mathrm{cyc}_m`$ and the identity $`\mathrm{cyc}(\mathrm{cyc}^{-1}(u))=u`$ give
```math
\mathrm{cyc}_m\bigl(\mathrm{cyc}^{-1}(\nu)\bigr)
=r^\times(u).
```
The underlying element of $`r^\times(u)`$ is the reduction $`r`$ of the underlying element of $`u`$ from $`\mathbb Z/N_1(s)\mathbb Z`$ to $`\mathbb Z/m\mathbb Z`$. This reduction is a ring homomorphism and preserves integer casts, so it sends the residue class of $`\nu`$ to the residue class of $`\nu`$. This is precisely the asserted equality.


## Formalization

[Pinned Lean declaration](https://github.com/lsernau/grh-lean/blob/72fead102f663d5c7a407964a13dc0cf9d977207/grh-compact/src/New/Data/Different.lean#L199-L202)

```lean
lemma Parameters.placeClass_placeOfInt (h : IsCoprime ν P.N₀) {m d} :
  (@placeClass P s m d (P.placeOfInt s ν)).1 = ν := by
  simp (disch := grind [Parameters, h.symm.of_isCoprime_of_dvd_left]) [placeClass, placeOfInt,
    unitsMap_val, towerDeg, coe_int_isUnit_iff_isCoprime, mul_left_iff, IsCoprime.pow_left, h.symm]
```
