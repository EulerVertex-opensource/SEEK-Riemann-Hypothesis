---
type: lemma
title: "Hasse’s norm theorem for totally positive elements of a cyclic extension"
status: draft
source:
  kind: note
depends_on: [lib_hasse_norm_theorem, lib_local_reciprocity_law, lib_conjugacy_of_extended_valuations, grh_abelian_lift_artin_at_of_mem_closure]
uses_definitions: [grh_field_emb, grh_cyclic_class, grh_artin_at, grh_fin_place]
tags: [lean, lean-source-deps, grh-lean, native, bridge, filled-from-lean]
formal:
  system: lean4
  decl: "hasse_norm"
  module: "Lib.ClassField.Global.NormTheorems"
  repo: "https://github.com/lsernau/grh-lean"
  rev: "72fead102f663d5c7a407964a13dc0cf9d977207"
  file: "Lib/ClassField/Global/NormTheorems.lean"
  lines: "46-53"
  statement_hash: "9c5c0f772fbe"
  proof_hash: "7c4d955f0cbc"
---

## Statement

Let $`L/K`$ be a Galois extension of number fields with cyclic Galois group, and let $`x\in K^\times`$. For each finite place $`v`$ of $`K`$, let $`K_v`$ be the completion and $`\iota_v\colon K\to K_v`$ the canonical embedding. Suppose that, for every finite place $`v`$,

```math
\iota_v(x)\in\overline{\{\iota_v(N_{L/K}(y)):y\in L\}}^{\,K_v}.
```

Here the closure is taken in the topological field $`K_v`$, and the range inside it includes the norm of $`0`$. Suppose also that $`\sigma(x)>0`$ for every field embedding $`\sigma\colon K\to\mathbb R`$. Then there exists $`z\in L^\times`$ such that $`N_{L/K}(z)=x`$.

## Proof

We apply the [Hasse norm theorem](../library/tate_global_class_field/assets/lib_hasse_norm_theorem.md). It remains to check its local condition at every place: at the finite places it comes from the closure hypothesis, and at the real places from total positivity.

Let $`v`$ be a finite place of $`K`$ and $`w`$ a place of $`L`$ above it. The extension $`L_w/K_v`$ is cyclic. By the [Local reciprocity law](../library/neukirch_algebraic_number_theory/assets/lib_local_reciprocity_law.md), the local norm group $`N_v=N_{L_w/K_v}(L_w^\times)`$ has finite index $`m`$ in $`K_v^\times`$. So it contains every $`m`$-th power, and it is open by openness of subgroups containing all $`n`$th powers; being an open subgroup, it is also closed in $`K_v^\times`$. For $`y\in L^\times`$, the image of $`N_{L/K}(y)`$ in $`K_v^\times`$ is $`\prod_{w'\mid v}N_{L_{w'}/K_v}(y)`$. The places $`w'`$ above $`v`$ are conjugate under $`\mathrm{Gal}(L/K)`$ by [existence and conjugacy of extensions of places](../library/neukirch_algebraic_number_theory/assets/lib_conjugacy_of_extended_valuations.md), so each $`L_{w'}`$ is $`K_v`$-isomorphic to $`L_w`$ and each factor lies in $`N_v`$. Thus the set $`\{\iota_v(N_{L/K}(y)):y\in L\}`$ lies in $`N_v\cup\{0\}`$, which is closed in $`K_v`$ because $`K_v^\times`$ is open in $`K_v`$. Since $`\iota_v(x)\ne0`$, the hypothesis gives $`\iota_v(x)\in N_v`$.

Let $`v`$ be an archimedean place and $`w`$ a place above it. If $`v`$ is complex, then $`N_{L_w/K_v}(L_w^\times)=\mathbb C^\times`$. If $`v`$ is real and $`L_w=\mathbb R`$, the local norm is the identity. If $`v`$ is real and $`L_w=\mathbb C`$, the local norm group is $`\mathbb R_{>0}`$, and it contains the image $`\sigma(x)>0`$ of $`x`$ under the real embedding $`\sigma`$ inducing $`v`$.

So the image of $`x`$ is a local norm at every place, and the [Hasse norm theorem](../library/tate_global_class_field/assets/lib_hasse_norm_theorem.md) gives $`z\in L^\times`$ with $`N_{L/K}(z)=x`$.

## Formalization

[Pinned Lean declaration](https://github.com/lsernau/grh-lean/blob/72fead102f663d5c7a407964a13dc0cf9d977207/grh-compact/src/Lib/ClassField/Global/NormTheorems.lean#L46-L53)

```lean
/-- Hasse's norm theorem. Let `L / K` be a cyclic extension of number fields. A totally positive
`x` in `K` that is a local norm (a limit of norms from `L`) at every finite place is a norm. -/
lemma hasse_norm [IsCyclic Gal(L/K)] (x : Kˣ) (H : ∀ v : FinPlace K,
  algebraMap K _ x ∈ closure (range fun y : L ↦ algebraMap K (LocField v) (norm K y))) (h :
  IsTotallyPositive x.1) : ∃ z : Lˣ, z.map (norm K) = x := by
  algebraize [Ω.fieldEmb L, (Ω.fieldEmb L).comp (algebraMap K L)]
  cases exists_char_of_isCyclic ‹_›
  exact (cyclicClass_eq_zero_iff_norm (J :=
    ‹_›) x).1 (h.exists_resH2_cyclicClass_eq_zero.choose_spec.elim (albert_brauer_hasse_noether _
    (·.abelianLift_artinAt_eq_one_iff.1 (abelianLift_artinAt_of_mem_closure (H _))) _))
```
