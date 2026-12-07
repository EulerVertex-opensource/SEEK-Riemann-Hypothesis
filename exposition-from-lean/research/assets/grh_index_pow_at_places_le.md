---
type: lemma
title: "Index bound for finite ideles that are powers at specified places"
status: draft
source:
  kind: note
depends_on: [lib_local_index_of_nth_powers, grh_index_pow_local_le]
uses_definitions: []
tags: [lean, lean-source-deps, grh-lean, native, bridge, filled-from-lean]
formal:
  system: lean4
  decl: "index_pow_at_places_le"
  module: "Lib.ClassField.Global.Avatars"
  repo: "https://github.com/lsernau/grh-lean"
  rev: "72fead102f663d5c7a407964a13dc0cf9d977207"
  file: "Lib/ClassField/Global/Avatars.lean"
  lines: "44-50"
  statement_hash: "35a7234fdfa1"
  proof_hash: "39a6ad9120e8"
---

## Statement

Let $`K`$ be a number field, let $`n\in\mathbb N`$ be nonzero, and let $`S`$ be a finite set of finite places of $`K`$. Write $`K_v`$ for the completion at $`v`$ and $`G=\mathbb A_{K,f}^\times`$ for the group of finite ideles. Define

```math
H=\{a\in G : a_v\in (K_v^\times)^n\text{ for every }v\in S\},
```

where $`(K_v^\times)^n=\{x^n:x\in K_v^\times\}`$. Then $`[G:H]`$ is nonzero and satisfies

```math
[G:H]\le n^{2|S|+[K:\mathbb Q]}.
```

Here the index is taken to be $`0`$ when the coset space is infinite, so the nonzero assertion gives finite index.

## Proof

The local input is the [index](../library/neukirch_algebraic_number_theory/assets/lib_local_index_of_nth_powers.md) of $`n`$-th powers in a $`p`$-adic field, in the form of [the local bound](grh_index_pow_local_le.md); the rest is counting. For $`v\in S`$ let $`H_v=\{a\in G:a_v\in(K_v^\times)^n\}`$, so that $`H=\bigcap_{v\in S}H_v`$. The component map $`G\to K_v^\times`$, $`a\mapsto a_v`$, is surjective (the finite idele with component $`x`$ at $`v`$ and $`1`$ elsewhere maps to $`x`$), and $`H_v`$ is the preimage of $`(K_v^\times)^n`$, so $`[G:H_v]=[K_v^\times:(K_v^\times)^n]`$. By the local bound this is finite and at most $`n^2\,\mathrm N(\mathfrak p_v^{a_v})`$, where $`a_v`$ is the exponent of $`\mathfrak p_v`$ in $`(n)`$. The map $`G/H\to\prod_{v\in S}G/H_v`$ is injective and $`S`$ is finite, so $`[G:H]`$ is finite, nonzero, and

```math
[G:H]\le\prod_{v\in S}n^2\,\mathrm N(\mathfrak p_v^{a_v})=n^{2|S|}\,\mathrm N\Bigl(\prod_{v\in S}\mathfrak p_v^{a_v}\Bigr)\le n^{2|S|}\,\mathrm N(n\mathcal O_K)=n^{2|S|+[K:\mathbb Q]}.
```

Here the ideal $`\prod_{v\in S}\mathfrak p_v^{a_v}`$ divides $`n\mathcal O_K`$, the absolute norm is multiplicative, and $`\mathrm N(n\mathcal O_K)=|N_{K/\mathbb Q}(n)|=n^{[K:\mathbb Q]}`$.

## Formalization

[Pinned Lean declaration](https://github.com/lsernau/grh-lean/blob/72fead102f663d5c7a407964a13dc0cf9d977207/grh-compact/src/Lib/ClassField/Global/Avatars.lean#L44-L50)

```lean
/-- For n ≠ 0 and a finite set S of finite places, the finite ideles that are n-th powers at all
places of S have finite index, at most n^(2|S| + [K:ℚ]). -/
lemma index_pow_at_places_le [Fintype S] :
  (idelesPowAt S n).index ≠ 0 ∧ (idelesPowAt S n).index ≤ n ^ (2 * S.ncard + Module.finrank ℚ K) :=
  have l v := index_comap_of_surjective _ (⟨_, @ideleAt_locIdele K _ _ v ·⟩) ▸ index_pow_local_le ..
  ⟨index_iInf_ne_zero (l · |>.1), by grw [index_iInf_le, (l _).2, Finset.prod_mul_distrib,
    ← map_prod, le_of_dvd _ (map_dvd _ (Fintype.prod_dvd_of_coprime (fun (v : S) _
    _ ↦ (v.1.isCoprime_of_ne _ (by lia)).pow) (pow_multiplicity_dvd ·.1.1 _)))] <;>
    simp [↓Ideal.absNorm_span_natCast, RingOfIntegers.rank, pow_add, pow_mul, NeZero.pos]⟩
```
