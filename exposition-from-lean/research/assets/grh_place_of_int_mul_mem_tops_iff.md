---
type: lemma
title: "Order modulo $N_0$ and preservation of top places under odd powers"
status: draft
source:
  kind: note
depends_on: [grh_place_of_int_pow]
uses_definitions: [grh_tops, grh_data_place_of_int, grh_data_o0, grh_parameters_place_class]
tags: [lean, lean-source-deps, grh-lean, native]
formal:
  system: lean4
  decl: "Data.placeOfInt_mul_mem_tops_iff"
  module: "New.Columns.JetExponentBound"
  repo: "https://github.com/lsernau/grh-lean"
  rev: "72fead102f663d5c7a407964a13dc0cf9d977207"
  file: "New/Columns/JetExponentBound.lean"
  lines: "34-36"
  statement_hash: "fb7382eb1bf0"
  proof_hash: "fbe88453fbcc"
---

## Statement

Let $`P`$ be a parameter record, let $`p\in\mathbb N`$, and let $`D'\in\mathrm{Data}(P)`$ be admissible data with exponent $`s`$. Let $`N_0`$ be the modulus of $`P`$, $`N_1=N_1(s)`$, and $`\Phi=\Phi_{D'}`$ the group of infinite places of the CM field $`E`$ of $`D'`$. Let $`\mathrm{cyc}_{N_0}\colon\Phi\to(\mathbb Z/N_0\mathbb Z)^\times`$ be the [reduction modulo](../definitions/grh_parameters_place_class.md) $`N_0`$ under the identification of $`\Phi`$ with $`(\mathbb Z/N_1\mathbb Z)^\times`$. An integer $`a`$ names the [place](../definitions/grh_data_place_of_int.md) $`\sigma_a`$ corresponding to its residue modulo $`N_1`$ when that residue is a unit, and names the identity place otherwise. Set $`\mathrm{Tops}=\{\tau\in\Phi:\mathrm{cyc}_{N_0}(\tau)=1\}`$, the set of [top places](../definitions/grh_tops.md), and $`o_0(p)=\mathrm{ord}(\mathrm{cyc}_{N_0}(\sigma_{-p}))`$, where the order is the [multiplicative order](../definitions/grh_data_o0.md). For every $`e\in\mathbb N`$, if $`e`$ is odd, then for every $`\tau\in \mathrm{Tops}`$,
```math
\sigma_{-(p^e)}\,\tau\in \mathrm{Tops}
\quad\Longleftrightarrow\quad o_0(p)\mid e.
```
The subscripts of $`\sigma`$ are integers, with $`p`$ viewed as an integer.

## Proof

Fix an odd $`e\in\mathbb N`$ and a place $`\tau\in \mathrm{Tops}`$. Write $`u=\sigma_{-p}`$. Oddness gives $`(-p)^e=-(p^e)`$ in $`\mathbb Z`$. Since [the infinite place attached to an integer respects natural powers](grh_place_of_int_pow.md), $`\sigma_{-(p^e)}=u^e`$. This identity applies to every integer, including those whose residue modulo $`N_1`$ is a nonunit.

By the definition of $`\mathrm{Tops}`$, we have $`\mathrm{cyc}_{N_0}(\tau)=1`$. Since $`\mathrm{cyc}_{N_0}`$ is a monoid homomorphism, it preserves multiplication and natural powers, so
```math
\mathrm{cyc}_{N_0}\bigl(\sigma_{-(p^e)}\,\tau\bigr)
=\mathrm{cyc}_{N_0}(u^e)\mathrm{cyc}_{N_0}(\tau)=\mathrm{cyc}_{N_0}(u)^e.
```
Thus the translated place belongs to $`\mathrm{Tops}`$ exactly when $`\mathrm{cyc}_{N_0}(u)^e=1`$. This is equivalent to $`\mathrm{ord}(\mathrm{cyc}_{N_0}(u))\mid e`$, which is $`o_0(p)\mid e`$ by definition. In the nonunit case $`u=1`$, so its image has order $`1`$ and both sides hold.

## Formalization

[Pinned Lean declaration](https://github.com/lsernau/grh-lean/blob/72fead102f663d5c7a407964a13dc0cf9d977207/grh-compact/src/New/Columns/JetExponentBound.lean#L34-L36)

```lean
/-- For odd e and a top τ (`Data.tops`), the place (−p^e)τ is a top if and only if `Data.o₀` p
divides e. -/
lemma Data.placeOfInt_mul_mem_tops_iff (o : Odd e) : ∀ τ ∈ D'.tops,
  D'.placeOfInt (-p ^ e) * τ ∈ D'.tops ↔ D'.o₀ p ∣ e := by
  simp_all [o₀, tops, ← o.neg_pow, ← placeOfInt_pow, orderOf_dvd_iff_pow_eq_one]
```
