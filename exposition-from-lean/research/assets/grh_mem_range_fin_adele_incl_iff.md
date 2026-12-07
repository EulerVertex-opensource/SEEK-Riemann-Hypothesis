---
type: lemma
title: "Galois descent for finite adeles"
status: draft
source:
  kind: note
depends_on: [lib_adeles_base_change_galois_invariants, grh_is_homeomorph_adele_combination]
uses_definitions: []
tags: [lean, lean-source-deps, grh-lean, native, bridge, filled-from-lean]
formal:
  system: lean4
  decl: "mem_range_finAdeleIncl_iff"
  module: "Lib.Adelic.Adeles.IdeleHilbert90"
  repo: "https://github.com/lsernau/grh-lean"
  rev: "72fead102f663d5c7a407964a13dc0cf9d977207"
  file: "Lib/Adelic/Adeles/IdeleHilbert90.lean"
  lines: "150-157"
  statement_hash: "f6035d246552"
  proof_hash: "66c9cdc42039"
---

## Statement

Let $`K`$ and $`L`$ be number fields with a specified $`K`$-algebra structure on $`L`$, and assume that $`L/K`$ is Galois. Write $`\mathbb A_{F,f}`$ for the ring of finite adeles of a number field $`F`$. Let $`\iota_{L/K}\colon\mathbb A_{K,f}\to\mathbb A_{L,f}`$ be the ring map induced by the structure embedding $`K\to L`$. For each $`\sigma\in\mathrm{Gal}(L/K)`$, let $`\sigma_{\mathbb A_f}\colon\mathbb A_{L,f}\to\mathbb A_{L,f}`$ be the ring map induced by $`\sigma`$. For every $`y\in\mathbb A_{L,f}`$,

```math
y\in\mathrm{im}(\iota_{L/K})\quad\Longleftrightarrow\quad \forall\sigma\in\mathrm{Gal}(L/K),\ \sigma_{\mathbb A_f}(y)=y.
```

For an embedding $`f\colon F\to E`$, the induced map on finite adeles takes its component at a finite place $`w`$ of $`E`$ from the component at the contracted place $`w|_f`$ of $`F`$, using the local map $`F_{w|_f}\to E_w`$ extending $`f`$.

## Proof

The cited result gives Galois descent for the full adeles: with $`\mathbb A_K`$ embedded in $`\mathbb A_L`$ place by place, the elements of $`\mathbb A_L`$ fixed by $`G=\mathrm{Gal}(L/K)`$ are exactly those of $`\mathbb A_K`$. The statement is the same assertion for finite adeles, and we obtain it by restricting to the finite factor. Write $`\mathbb A_L=\mathbb A_{L,\infty}\times\mathbb A_{L,f}`$ and similarly for $`K`$. The embedding $`\mathbb A_K\subseteq\mathbb A_L`$ respects this decomposition and is $`\iota_{L/K}`$ on the finite factor. The action of $`\sigma\in G`$ on $`\mathbb A_L`$ through its action on $`L`$ also respects it, and on $`\mathbb A_{L,f}`$ it is $`\sigma_{\mathbb A_f}`$: both move the component at $`w`$ to the place $`\sigma(w)`$ via the continuous extension of $`\sigma`$ to the completions.

If $`y=\iota_{L/K}(x)`$, then $`(0,y)`$ lies in $`\mathbb A_K`$, hence is fixed by every $`\sigma`$, so $`\sigma_{\mathbb A_f}(y)=y`$. Conversely, if $`\sigma_{\mathbb A_f}(y)=y`$ for every $`\sigma`$, then $`(0,y)\in\mathbb A_L`$ is $`G`$-invariant. By [Galois descent for adeles](../library/cassels_global_fields/assets/lib_adeles_base_change_galois_invariants.md) it equals the image of some $`(x_\infty,x)\in\mathbb A_K`$. Comparing finite components gives $`y=\iota_{L/K}(x)`$.

## Formalization

[Pinned Lean declaration](https://github.com/lsernau/grh-lean/blob/72fead102f663d5c7a407964a13dc0cf9d977207/grh-compact/src/Lib/Adelic/Adeles/IdeleHilbert90.lean#L150-L157)

```lean
/-- Galois descent for finite adeles: if L/K is Galois, a finite adele y of L comes from a
finite adele of K exactly when every σ in Gal(L/K) fixes y. -/
lemma mem_range_finAdeleIncl_iff [IsGalois K L] {y} : y ∈ (finAdeleIncl K L).range ↔ ∀ σ : Gal(L/K),
  adeleMap σ y = y := by
  have (σ : Gal(L/K)) := by simpa using σ.toAlgHom.comp_algebraMap
  cases' trace_surjective K L 1 with c
  use by aesop, fun h ↦ ((isHomeomorph_adeleCombination (finBasis ..)).3.2 (c • y)).imp' (∑ i, trace
    K L _ • · i) fun a ha ↦ by simpa [← map_sum _, sum_comm, ← mul_sum, Algebra.smul_def, commutes,
    ← trace_eq_sum_automorphisms, Fintype.linearCombination, *] using
    congr(∑ σ : Gal(L/K), adeleMap σ.toRingHom $ha)
```
