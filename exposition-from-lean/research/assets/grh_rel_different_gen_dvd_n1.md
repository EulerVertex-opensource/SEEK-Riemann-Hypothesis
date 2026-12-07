---
type: lemma
title: "The relative different generator divides the cyclotomic order"
status: draft
source:
  kind: note
depends_on: [grh_rel_different_spec, grh_is_primitive_root_zeta_int]
uses_definitions: [grh_rel_different_gen, grh_parameters_n1]
tags: [lean, lean-source-deps, grh-lean, native]
formal:
  system: lean4
  decl: "Parameters.relDifferentGen_dvd_N₁"
  module: "New.Data.Different"
  repo: "https://github.com/lsernau/grh-lean"
  rev: "72fead102f663d5c7a407964a13dc0cf9d977207"
  file: "New/Data/Different.lean"
  lines: "319-319"
  statement_hash: "e17f18840f92"
  proof_hash: "1034a863c6e9"
---

## Statement

Let $`P=(N_0,d)`$ be a parameter pair with $`N_0,d\in\mathbb N`$, $`18480\mid N_0`$, $`d`$ prime, $`N_0\mid 2(d+1)`$, and $`N_0\nmid d+1`$. For every $`s\in\mathbb N`$, set $`N=N_1(P,s)=N_0\,3^{\lfloor\log_3 s\rfloor+5}2^s`$, where $`\lfloor\log_3 s\rfloor`$ is the integer part of the base-$`3`$ logarithm for $`s\ge 1`$ and is read as $`0`$ for $`s=0`$. Let $`K=\mathbb Q(i\sqrt d)`$, let $`E=E(P,s)`$ be the $`N`$-th cyclotomic extension of $`K`$, and let $`\zeta`$ be the chosen primitive $`N`$-th root of unity, viewed in the ring of integers $`\mathcal O_E`$. Write $`\Phi_N`$ for the $`N`$-th cyclotomic polynomial over $`\mathcal O_E`$. Then the [relative different generator](../definitions/grh_rel_different_gen.md) $`\delta_{E/K}=\Phi_N'(\zeta)`$ divides the image of $`N`$ in $`\mathcal O_E`$.

## Proof

Fix $`P`$ and $`s`$. The element $`\zeta`$ is [a primitive](grh_is_primitive_root_zeta_int.md) $`N`$-th root of unity in $`\mathcal O_E`$. Apply [the description of the relative different by the cyclotomic derivative](grh_rel_different_spec.md) with $`z=\zeta`$. Its first part states that the evaluation at $`\zeta`$ of the formal derivative of the $`N`$-th cyclotomic polynomial over $`\mathcal O_E`$ divides the natural-number cast of $`N`$ in that ring. This evaluation is exactly $`\delta_{E/K}`$ by definition, so the first part gives the claimed divisibility.


## Formalization

[Pinned Lean declaration](https://github.com/lsernau/grh-lean/blob/72fead102f663d5c7a407964a13dc0cf9d977207/grh-compact/src/New/Data/Different.lean#L319-L319)

```lean
lemma relDifferentGen_dvd_N₁ : P.relDifferentGen s ∣ P.N₁ s := by simp [↓relDifferent_spec]
```
