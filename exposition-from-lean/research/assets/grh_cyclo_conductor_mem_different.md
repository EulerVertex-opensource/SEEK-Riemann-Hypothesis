---
type: lemma
title: "The product $N_1d$ lies in the different of $E/\\mathbb Q$"
status: draft
source:
  kind: note
depends_on: [grh_different_eq_span_rel_different_gen_mul, grh_rel_different_gen_dvd_n1, grh_sqrt_neg_d_in_e_dvd]
uses_definitions: [grh_parameters_n1, grh_parameters_e, grh_rel_different_gen, grh_sqrt_neg_d_in_e]
tags: [lean, lean-source-deps, grh-lean, native]
formal:
  system: lean4
  decl: "Parameters.cycloConductor_mem_different"
  module: "New.Data.Different"
  repo: "https://github.com/lsernau/grh-lean"
  rev: "72fead102f663d5c7a407964a13dc0cf9d977207"
  file: "New/Data/Different.lean"
  lines: "330-332"
  statement_hash: "e62ccb7291a7"
  proof_hash: "7de9031efdb6"
---

## Statement

Let $`N_0,d\in\mathbb N`$ satisfy $`18480\mid N_0`$, with $`d`$ prime, $`N_0\mid 2(d+1)`$, and $`N_0\nmid d+1`$. For every $`s\in\mathbb N`$, set $`N_1=N_0\,3^{\lfloor\log_3 s\rfloor+5}2^s`$, where $`\lfloor\log_3 s\rfloor`$ is read as $`0`$ for $`s=0`$. Let $`K=\mathbb Q(i\sqrt d)\subseteq\mathbb C`$ and let $`E=K(\zeta)`$ be the cyclotomic extension obtained by adjoining a primitive $`N_1`$-th root of unity $`\zeta`$. Then the image of $`N_1d`$ in the ring of integers $`\mathcal O_E`$ belongs to the different ideal $`\mathfrak D_{E/\mathbb Q}`$ of $`\mathcal O_E`$ over $`\mathbb Z`$.

## Proof

Fix the parameters and $`s`$. Since $`N_0`$ divides the positive integer $`2(d+1)`$, $`N_0>0`$, so $`N_1>0`$. Write $`R=\mathcal O_E`$ and let $`\iota\colon\mathbb Z\to R`$ be the canonical map. Let $`\delta_{E/K}=\Phi_{N_1}'(\zeta)\in R`$ be the [generator of the relative different](../definitions/grh_rel_different_gen.md), evaluated at the chosen integral root of unity, and let $`\sqrt{-d}\in R`$ [↗](../definitions/grh_sqrt_neg_d_in_e.md) be the image of $`i\sqrt d\in\mathcal O_K`$.

By [the description of the absolute different](grh_different_eq_span_rel_different_gen_mul.md) of $`E`$, the different $`\mathfrak D_{E/\mathbb Q}`$ is the principal ideal $`(\delta_{E/K}\sqrt{-d})`$ of $`R`$. The divisibilities $`\delta_{E/K}\mid N_1`$ [↗](grh_rel_different_gen_dvd_n1.md) and $`\sqrt{-d}\mid d`$ [↗](grh_sqrt_neg_d_in_e_dvd.md) give $`a,b\in R`$ with $`\iota(N_1)=\delta_{E/K}a`$ and $`\iota(d)=\sqrt{-d}\,b`$. Multiplicativity of the canonical map and commutativity of $`R`$ give

```math
\iota(N_1d)=\iota(N_1)\iota(d)=(\delta_{E/K}a)(\sqrt{-d}\,b)=(\delta_{E/K}\sqrt{-d})(ab).
```

Thus $`\iota(N_1d)`$ is a multiple of $`\delta_{E/K}\sqrt{-d}`$ and belongs to $`(\delta_{E/K}\sqrt{-d})`$. This proves the claimed membership in the different.


## Formalization

[Pinned Lean declaration](https://github.com/lsernau/grh-lean/blob/72fead102f663d5c7a407964a13dc0cf9d977207/grh-compact/src/New/Data/Different.lean#L330-L332)

```lean
/-- The integer N₁d lies in the different of E over ℚ. -/
lemma cycloConductor_mem_different : ↑(P.N₁ s * P.d) ∈ differentIdeal ℤ (𝓞 (P.E s)) := by
  grw [Nat.cast_mul, different_eq_span_relDifferentGen_mul, mem_span_singleton,
    relDifferentGen_dvd_N₁, sqrtNegDInE_dvd]
```
