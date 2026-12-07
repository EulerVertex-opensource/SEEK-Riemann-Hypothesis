---
type: lemma
title: "Every thick place has class minus one modulo $N_0$"
status: draft
source:
  kind: note
depends_on: []
uses_definitions: [grh_parameters_2, grh_data_2, grh_parameters_place_class, grh_parameters_n1, grh_tower_deg]
tags: [lean, lean-source-deps, grh-lean, native]
formal:
  system: lean4
  decl: "Data.placeClass_of_thick"
  module: "New.Data.Magnitudes"
  repo: "https://github.com/lsernau/grh-lean"
  rev: "72fead102f663d5c7a407964a13dc0cf9d977207"
  file: "New/Data/Magnitudes.lean"
  lines: "34-35"
  statement_hash: "27fff9aec9bf"
  proof_hash: "d0c99bfd6219"
---

## Statement

Let $`P`$ be an [admissible parameter pair](../definitions/grh_parameters_2.md) and let $`D`$ be an [admissible datum](../definitions/grh_data_2.md) over $`P`$. Write $`N_0`$ for the modulus of $`P`$ and $`s`$ for the tower exponent of $`D`$. The set $`\mathrm{Thick}`$ of thick places of $`D`$ is a finite subset of $`\Phi`$, the set of infinite places of the cyclotomic extension $`E=K(\zeta_{N_1})`$, where $`N_1=N_1(P,s)`$. Let $`\mathrm{cyc}_{N_0}\colon \Phi\to(\mathbb Z/N_0\mathbb Z)^\times`$ be the [place-class homomorphism](../definitions/grh_parameters_place_class.md) obtained by reducing the cyclotomic class modulo $`N_0`$ from modulus $`N_1`$. Then for every $`\sigma\in\Phi`$ with $`\sigma\in \mathrm{Thick}`$, one has $`\mathrm{cyc}_{N_0}(\sigma)=-1`$ in $`(\mathbb Z/N_0\mathbb Z)^\times`$.

## Proof

Put $`\ell=\lfloor\log_3 s\rfloor`$ for $`s\ge 1`$, with value $`0`$ at $`s=0`$. By the definitions of $`N_1`$ [↗](../definitions/grh_parameters_n1.md) and of the [tower degree](../definitions/grh_tower_deg.md) $`3^{\lfloor\log_3s\rfloor+5}2^s`$,

```math
N_1(P,s)=N_0\bigl(3^{\ell+5}2^s\bigr).
```

Thus $`N_0\mid N_1(P,s)`$ with witness $`3^{\ell+5}2^s`$; this is the divisibility used to define $`\mathrm{cyc}_{N_0}`$ in the conclusion. Also $`N_0\mid N_0\,3^{\ell+5}`$ with witness $`3^{\ell+5}`$. Apply the condition on thick places in the definition of admissible data, with modulus $`q=N_0`$ and these two divisibilities. It gives $`\mathrm{cyc}_{N_0}(\sigma)=-1`$ for every $`\sigma\in \mathrm{Thick}`$.


## Formalization

[Pinned Lean declaration](https://github.com/lsernau/grh-lean/blob/72fead102f663d5c7a407964a13dc0cf9d977207/grh-compact/src/New/Data/Magnitudes.lean#L34-L35)

```lean
lemma placeClass_of_thick : ∀ σ ∈ D.thick, P.placeClass ⟨_, rfl⟩ σ = -1 :=
  D.thick_eq_neg_one_mod _ ⟨_, rfl⟩
```
